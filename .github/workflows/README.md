# GitHub Actions — workflows

## release.yml — versioned npm releases

Triggers on semver tags (`v*.*.*`). Creates a GitHub Release with changelog
notes and publishes `@namuh-eng/expn-sdk` and `@namuh-eng/expn-cli` to npm.

### Cutting a release

```sh
# 1. Bump version in both package.json files and commit the bump to main:
node -e "const f='packages/sdk/package.json', p=JSON.parse(require('fs').readFileSync(f)); \
  p.version='0.2.0'; require('fs').writeFileSync(f, JSON.stringify(p,null,2)+'\n')"
node -e "const f='apps/cli/package.json', p=JSON.parse(require('fs').readFileSync(f)); \
  p.version='0.2.0'; require('fs').writeFileSync(f, JSON.stringify(p,null,2)+'\n')"
git add packages/sdk/package.json apps/cli/package.json
git commit -m "chore: bump version to 0.2.0"
git push

# 2. Tag and push (triggers release.yml):
bash scripts/tag-release.sh 0.2.0
```

### Required repository secret

`NPM_TOKEN` — an npm automation token with publish rights for `@namuh-eng`.
Set it under **Settings → Secrets and variables → Actions → Secrets**.

### Pre-release tags

Tags with a hyphen suffix (e.g. `v1.0.0-beta.1`) are published to npm and
marked as a GitHub pre-release automatically.

---

## publish-cli.yml — manual / emergency publish

Manual workflow with an explicit dry-run toggle. Use this for out-of-band
publishes or to verify packaging without releasing. For normal releases, use
`scripts/tag-release.sh` and `release.yml` instead.

---

# GitHub Actions — deploy

`deploy.yml` ships `exponential` to ECS Fargate. It runs only when a maintainer
selects **Actions → Deploy → Run workflow**. Pushes to `main` do not trigger
production deployments.

The job runs on GitHub-hosted Ubuntu and assumes `AWS_DEPLOY_ROLE_ARN` through
GitHub OIDC. Leave the smoke test and autoscaling enabled unless you
intentionally need to skip one.

## One-time setup

Set the repository variable `AWS_DEPLOY_ROLE_ARN` to an IAM role that trusts
GitHub's OIDC provider for this repository and the ref you deploy from.

These are **infrastructure identifiers**, not secrets. Set them under
**Settings → Secrets and variables → Actions → Variables** (the "Variables"
tab, *not* Secrets). They're the same values currently in `.env` after
running `scripts/prepare-ecs-deploy-env.sh`.

| Variable                          | Notes                                                                |
|-----------------------------------|----------------------------------------------------------------------|
| `AWS_REGION`                      | Optional, defaults to `us-east-1`                                    |
| `APP_NAME`                        | Optional, defaults to `exponential`                                  |
| `ECS_EXECUTION_ROLE_ARN`          | Created by `prepare-ecs-deploy-env.sh`                               |
| `ECS_TASK_ROLE_ARN`               | Created by `prepare-ecs-deploy-env.sh`                               |
| `DATABASE_URL_SECRET_ARN`         | Secrets Manager ARN                                                  |
| `REDIS_URL_SECRET_ARN`            | Secrets Manager ARN                                                  |
| `SESSION_SECRET_SECRET_ARN`       | Secrets Manager ARN                                                  |
| `PROVIDER_CREDENTIAL_ENCRYPTION_KEY_SECRET_ARN` | Secrets Manager ARN for provider credential encryption key |
| `PROVIDER_CREDENTIAL_ENCRYPTION_KEY_ID` | Optional key id label, defaults to `env:v1` |
| `GOOGLE_CLIENT_ID_SECRET_ARN`     | Secrets Manager ARN                                                  |
| `GOOGLE_CLIENT_SECRET_SECRET_ARN` | Secrets Manager ARN                                                  |
| `METRICS_TOKEN_SECRET_ARN`        | Secrets Manager ARN for the RED metrics token                        |
| `STRIPE_WEBHOOK_SIGNING_SECRET_SECRET_ARN` | Secrets Manager ARN for Stripe webhook signatures           |
| `STRIPE_SECRET_KEY_SECRET_ARN`    | Secrets Manager ARN for the Stripe API key                            |
| `STRIPE_CLOUD_TEAM_PRICE_ID`      | Stripe Team price ID                                                  |
| `STRIPE_CLOUD_BUSINESS_PRICE_ID`  | Stripe Business price ID                                              |
| `PUBLIC_BASE_URL`                 | `https://<your-domain>` (or `http://<alb-dns>`)                      |
| `PRIV_SUBNET_A`, `PRIV_SUBNET_B`  | Private subnet IDs                                                   |
| `APP_SG`                          | App security group ID                                                |
| `ALB_SG`                          | ALB security group ID                                                |
| `API_TG_ARN`                      | API target-group ARN                                                 |
| `WEB_TG_ARN`                      | Web target-group ARN                                                 |
| `OTEL_EXPORTER_OTLP_ENDPOINT`     | Optional                                                             |
| `EXPONENTIAL_TRUSTED_PROXIES`     | Optional                                                             |
| `AWS_DEPLOY_ROLE_ARN`             | Required IAM role for GitHub OIDC                                    |

Set all four Stripe variables together, or leave all four unset.

Copy values straight from your local `.env`. Example one-liner to read them
out of `.env` for paste-in (run on your laptop):

```sh
for k in AWS_REGION APP_NAME ECS_EXECUTION_ROLE_ARN ECS_TASK_ROLE_ARN \
         DATABASE_URL_SECRET_ARN REDIS_URL_SECRET_ARN \
         SESSION_SECRET_SECRET_ARN PROVIDER_CREDENTIAL_ENCRYPTION_KEY_SECRET_ARN \
         PROVIDER_CREDENTIAL_ENCRYPTION_KEY_ID METRICS_TOKEN_SECRET_ARN \
         STRIPE_WEBHOOK_SIGNING_SECRET_SECRET_ARN STRIPE_SECRET_KEY_SECRET_ARN \
         STRIPE_CLOUD_TEAM_PRICE_ID STRIPE_CLOUD_BUSINESS_PRICE_ID \
         GOOGLE_CLIENT_ID_SECRET_ARN GOOGLE_CLIENT_SECRET_SECRET_ARN \
         PUBLIC_BASE_URL PRIV_SUBNET_A PRIV_SUBNET_B APP_SG ALB_SG \
         API_TG_ARN WEB_TG_ARN OTEL_EXPORTER_OTLP_ENDPOINT \
         EXPONENTIAL_TRUSTED_PROXIES; do
  v=$(grep "^${k}=" .env 2>/dev/null | head -n1 | cut -d= -f2-)
  printf '%-40s %s\n' "$k" "${v:-<unset>}"
done
```

Or programmatically via `gh`:

```sh
gh variable set AWS_REGION --body "us-east-1"
gh variable set ECS_EXECUTION_ROLE_ARN --body "arn:aws:iam::...:role/exponential-ecs-execution-role"
# ...etc
```

`scripts/prepare-ecs-deploy-env.sh` reuses existing `DATABASE_URL_SECRET_ARN`
and `REDIS_URL_SECRET_ARN` values by default so local development URLs are not
mirrored into production accidentally. Set `SYNC_DEPLOY_SECRET_VALUES=true`
only when you intentionally want to overwrite the backing Secrets Manager
values from the current shell environment.

## Troubleshooting

See the [deploy recovery runbook](../../docs/deploy-runner-recovery.md) for
GitHub Actions and OIDC troubleshooting, or to deploy locally with `make deploy`.
The workflow reads its configuration from repository variables, not `.env`.
