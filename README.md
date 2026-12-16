# 407ETR/.github

Organization-wide GitHub defaults for 407ETR repositories.

> This repository is **public**: never put secrets, internal URLs, account ids or hostnames here.

| Path | Purpose |
|---|---|
| `PULL_REQUEST_TEMPLATE.md` | Default pull request template for repos that don't have their own |
| `workflow-templates/` | Starter workflows shown under **Actions → New workflow → By 407ETR** |

## Workflow templates

Templates are **not applied automatically**. A repo gets one only when someone picks it under **Actions → New workflow** and commits the file. Each template is a small caller of a reusable workflow in [407ETR/config-gha](https://github.com/407ETR/config-gha) (`@main`), where the actual pipeline lives. Changing a template doesn't change repos that already use it; changing config-gha changes all of them.

GitHub suggests these templates for repos with a `pom.xml` at the root.

| Template (file) | Workflow name | Trigger | Calls (config-gha) |
|---|---|---|---|
| ROSA Java: build and deploy to dev (`java-rosa-deploy.yml`) | `BuildAndDeployDEV` | push to any branch, manual | `java-deployment.yml` |
| ROSA Java: promote to qa (`java-rosa-promotion-qa.yml`) | `PromotionQA` | manual | `java-promotion-qa.yml` |
| ROSA Java: promote to uat (`java-rosa-promotion-uat.yml`) | `PromotionUAT` | manual, CHG required | `java-promotion-uat.yml` |
| ROSA Java: promote to prd (`java-rosa-promotion-prd.yml`) | `PromotionPRD` | manual, CHG required | `java-promotion-prd.yml` |
| ROSA Java: remove legacy Jenkins ArgoCD app (`java-rosa-remove-legacy-argocd-app.yml`) | `RemoveLegacyArgoCDApp` | manual (one-off migration) | `java-remove-legacy-argocd-app.yml` |

### Behaviour

- **Deploy (`BuildAndDeployDEV`):**
  - a push to the default branch builds and deploys to dev;
  - a push to any other branch builds and tests only;
  - a manual run from the default branch always builds and deploys;
  - a manual run from any other branch builds only, unless the `deploy` checkbox is ticked (GitHub shows the checkbox for every branch; it's ignored on the default branch);
  - there is no `pull_request` trigger, because the push run already reports its status on the PR.
- **Promotions:**
  - qa: promotes the current dev image or a given image tag. `allow-any-branch` is for testing only.
  - uat: promotes the image currently in qa.
  - prd: promotes the image currently in uat.
  - uat and prd only accept images built from `main` or `release-*`, and need approval in the repo's `uat` / `prd` GitHub environment.
- **Remove legacy ArgoCD app:** run once per env (dev, qa) before the first GitHub Actions deploy there. It defaults to a dry run; `restore` rolls back using the commit id printed by the delete run.
- **Vault:** every template grants `id-token: write`.
  - deploy, qa and uat use GitHub OIDC (`vault-auth: 'oidc'`);
  - prd and remove-legacy still use AppRole until OIDC is set up for them.
  - All use `secrets: inherit`.

### Using a template

1. Check that the repo doesn't already have an equivalent workflow, under any file name. Two workflows with the same triggers both run: every push to the default branch would deploy twice. Edit or delete the existing one instead.
2. **Actions → New workflow → By 407ETR**, pick the template and commit it.
3. Replace `<team-name>` with your team (it becomes the `<env>-<team-name>` OpenShift namespace and the image repository). Use the same value in every workflow of the repo.
4. Deploy template only: set `app-profile` (`springboot-api`, `quarkus-api`, `springboot-subscriber`, ...).
5. Create the GitHub environments the pipeline needs (`dev`, `qa`, `uat`, `prd`), with required reviewers for `uat` and `prd`.
   - For `uat` and `prd`, also set **Deployment branches and tags** to *Selected branches*: `main` and `release-*`. Promotions can then only run from those branches.
   - This needs repo admin, and templates can't set it.

See the config-gha README and its `migration/README.md` for the full pipeline and the migration steps from Jenkins.

### Changing a template

- Each template is two files: `<name>.yml` and `<name>.properties.json` (display name, description, icon, categories, `filePatterns`). Keep them in sync.
- In `.yml` files, `$default-branch` is replaced with the repo's default branch when the template is used.
- Templates never overwrite an existing file, so changes only reach new adopters. Tell existing repos when a change matters to them.
