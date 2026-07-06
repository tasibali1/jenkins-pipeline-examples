# jenkins-pipeline-examples

Reference Jenkinsfiles pulled from real service pipelines and trimmed down
to their essentials. Use these as a starting point, not a copy-paste-and-
ship template - branch names, credential IDs, and cluster names are all
placeholders.

## Examples

| Path | Demonstrates |
|---|---|
| `nodejs-app/Jenkinsfile` | Per-stage docker agents (`node:20-alpine`), npm ci/lint/test with JUnit reporting, image build + ECR push via `aws ecr get-login-password`, branch-based deploy (dev on `develop`, prod on `main` behind an `input` gate) |
| `python-app/Jenkinsfile` | venv setup without a container agent, `ruff` for lint, `pytest` with coverage archived as an HTML report |
| `terraform-infra/Jenkinsfile` | Single parameterized job (`ACTION`: plan/apply/destroy, `ENV`: dev/staging/prod), Terraform workspace per environment, plan file archived as a build artifact, apply/destroy both gated with `input` and a restricted `submitter` |
| `docker-multiarch/Jenkinsfile` | `docker buildx create`/`use`, multi-platform build (`linux/amd64,linux/arm64`) with `--push` in one step |

## Plugins these assume

- Docker Pipeline (`docker.build`, `docker.withRegistry`, `docker { image ... }` agents)
- Pipeline: AWS Steps, or just the AWS CLI on the agent (examples use both
  patterns interchangeably - pick one and be consistent within a repo)
- Pipeline Utility Steps (JUnit, archiveArtifacts already ship with core)
- Slack Notification plugin, if wiring up `notifySlack` from
  `jenkins-shared-library` alongside these

## Credentials IDs referenced

None of these are real. Set up equivalents in your own Jenkins credentials
store before reusing:

- `ghcr-creds` - username/password (or PAT) for ghcr.io, used in `docker-multiarch`
- ECR auth in `nodejs-app` goes through the instance/agent's IAM role via
  `aws ecr get-login-password` rather than a stored credential - simpler if
  your agents already run with an appropriate role attached

## Notes

- These are agent-agnostic where possible but `docker-multiarch` needs a
  real Docker daemon with buildx support, hence `agent { label 'docker' }`.
  Adjust the label to whatever your Jenkins controller uses.
- The `terraform-infra` example uses `terraform workspace` for environment
  separation. If your setup uses separate state backends per environment
  instead (see `jenkins-shared-library`'s `terraformPlanApply`), swap the
  workspace select/new lines for a `-backend-config` per env.
- None of these have retry logic on the deploy steps. `kubectl rollout
  status` will fail the build on timeout, which is the behavior we want -
  investigate rather than auto-retry a bad rollout.
