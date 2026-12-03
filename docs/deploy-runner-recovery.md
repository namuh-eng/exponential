# Deploy Recovery

The [Deploy workflow](../.github/workflows/deploy.yml) runs manually on
GitHub-hosted Ubuntu. Pushes to `main` do not deploy production.

## Troubleshoot a workflow run

1. Open **Actions → Deploy** and check the job log for the failing step.
2. If AWS credential setup fails, verify that the repository variable
   `AWS_DEPLOY_ROLE_ARN` is set and that the IAM role trusts GitHub OIDC for
   this repository and the ref selected in **Run workflow**.
3. If the deploy script reports a missing variable, check the
   [repository variable list](../.github/workflows/README.md#one-time-setup).
4. To retry, use **Actions → Deploy → Run workflow** and select the intended
   ref. Leave smoke testing and autoscaling enabled unless intentionally
   bypassing one for an incident.

## Break-glass from a credentialed laptop

Use this path when production needs a deploy and the GitHub Actions workflow
is unavailable.

Prerequisites:

- AWS CLI is authenticated to the production account.
- Docker is running and can build Linux amd64 images.
- Node and pnpm are available through the repo toolchain.
- `.env` contains the ECS, target-group, subnet, security-group, public URL,
  and Secrets Manager ARN values created by `scripts/prepare-ecs-deploy-env.sh`.
- The current branch and commit are the exact revision you intend to deploy.

Deploy:

```sh
git fetch origin
git status --short --branch
make deploy
```

`make deploy` runs:

```sh
RUN_PROD_SMOKE=true IMAGE_TAG=$(git rev-parse --short HEAD) bash scripts/deploy-ecs.sh
```

If you need to run the command directly, keep `RUN_PROD_SMOKE=true` unless a
maintainer explicitly accepts the risk. After the script finishes, verify the
web, API, and metrics checks printed by `scripts/smoke-prod.sh`.
