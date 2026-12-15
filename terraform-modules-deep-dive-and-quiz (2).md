# Terraform on AWS: Module Design Deep Dive + 20 Interview Q&As

## Part 1: Deep dive

### 1. Module boundaries

**Rule of thumb:** a module = one component with one lifecycle and one owner.

| Too small | Right size | Too big |
|---|---|---|
| `aws_s3_bucket` wrapper that just passes args through | `s3-bucket` (bucket + encryption + versioning + public-access-block + policy) | `platform` (VPC + EKS + RDS + apps) |

Three layers many teams use:
1. **Resource modules**: opinionated building blocks (secure S3 bucket, IAM role, SG).
2. **Infrastructure / service modules**: compose resource modules into a capability (e.g. `eks-cluster` = EKS + node groups + IRSA + addons).
3. **Root / live configurations**: per env + per stack; only call modules and set values.

Design principles:
- **Secure by default** (encryption on, public access blocked); let callers opt out explicitly.
- **Small, explicit interface**: typed variables, `validation`, `description` on everything, `sensitive = true` where relevant.
- **No providers/backends inside child modules**: declare `required_providers` in `versions.tf`; pass aliased providers via `providers = { aws.us_east_1 = aws.us_east_1 }`.
- **Don't hardcode** account IDs, regions, AMIs; use data sources or inputs.
- Prefer `for_each` over `count` for collections (stable addresses keyed by name).
- Use `optional()` object attributes (TF ≥1.3) for flexible but typed inputs.

```hcl
variable "buckets" {
  type = map(object({
    versioning = optional(bool, true)
    lifecycle_days = optional(number)
  }))
}
```

### 2. State splitting (blast radius)

**Why split:** smaller plans (faster), smaller blast radius, fewer people need access to sensitive stacks, parallel teams don't block each other on the lock.

**How to split, typical AWS layering:**
```
envs/prod/
  00-bootstrap/   # state bucket, OIDC role (often created once)
  10-network/     # VPC, subnets, TGW, endpoints
  20-security/    # KMS, IAM baselines
  30-data/        # RDS, ElastiCache (protect with prevent_destroy)
  40-compute/     # EKS / ECS
  50-apps/        # per-service resources
```
Split by: **rate of change**, **ownership**, **criticality**, **account/region**.

**Sharing values between stacks:**
- `terraform_remote_state` data source: simple, but consumer needs read access to the whole producer state.
- **SSM Parameter Store / Secrets Manager** outputs: decoupled, least privilege (preferred at scale).
- Data source lookups by tag (`data "aws_vpc" { tags = {...} }`).

**Backend (S3):**
```hcl
terraform {
  backend "s3" {
    bucket       = "org-tfstate-prod"
    key          = "network/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true   # S3 native locking (TF >= 1.10); older setups use dynamodb_table
  }
}
```
Bucket: versioning on, SSE-KMS, public access blocked, restricted IAM, ideally in a separate management account.

**Moving resources between states with no downtime:**
- Same state, refactor → `moved { from = ... to = ... }` blocks (declarative, reviewed in plan).
- Different state → TF ≥1.7: `removed { from = ... lifecycle { destroy = false } }` in the old config + `import { to = ..., id = ... }` block in the new config. Plan both: old shows "forget", new shows "import", **zero** destroy/create.
- Legacy CLI way: `terraform state mv -state-out=...` or `state rm` + `terraform import`.
- Always: back up state, freeze applies during the move, verify `plan` is clean afterwards.

### 3. Module testing

Testing pyramid:
1. **Static**: `terraform fmt -check`, `terraform validate`, `tflint` (AWS ruleset), security scan with `checkov` / `trivy config` (tfsec merged into Trivy).
2. **Policy as code**: OPA/Conftest or Sentinel against `terraform show -json plan.out` (e.g. "no public S3", "all resources tagged", "instance types allowed").
3. **Unit-ish tests**: native `terraform test` (TF ≥1.6) with `command = plan` and, since 1.7, `mock_provider`, so no real AWS calls.
4. **Integration tests**: `terraform test` with `command = apply`, or **Terratest** (Go) in a sandbox account; assert real behaviour (e.g. HTTP 200 from ALB), then destroy.

```hcl
# tests/bucket.tftest.hcl
mock_provider "aws" {}

variables { name = "demo-bucket" }

run "encryption_enabled" {
  command = plan
  assert {
    condition     = aws_s3_bucket_server_side_encryption_configuration.this.rule[0].apply_server_side_encryption_by_default[0].sse_algorithm == "aws:kms"
    error_message = "Bucket must use KMS encryption"
  }
}
```

Also: `examples/` folder doubles as integration-test fixtures; run them on PR in an ephemeral account; use `precondition`/`postcondition` and `check {}` blocks for runtime guards.

### 4. Versioning and release

- SemVer tags; **MAJOR** = breaking input/output/resource-address change, MINOR = new feature, PATCH = fix.
- Callers pin: registry `version = "~> 2.1"` or git `?ref=v2.1.3`.
- Commit `.terraform.lock.hcl` in root modules (provider pinning); child modules use `>=` constraints only.
- CHANGELOG + `terraform-docs` generated README; release automation (release-please / semantic-release).
- Dependabot/Renovate to bump module and provider versions across env repos.

### 5. CI/CD flow

```
PR opened → fmt/validate/tflint → checkov/trivy → terraform test
         → plan (per changed stack) → plan posted as PR comment → review
merge    → plan again (or use saved plan artifact) → manual approval (prod) → apply
nightly  → plan -detailed-exitcode on all stacks → alert on drift (exit code 2)
```
- Auth: **GitHub Actions/GitLab OIDC → AssumeRole**; separate plan (read-only) vs apply roles.
- Only CI applies to prod; humans have read-only.
- Tools: Atlantis, HCP Terraform/TFC, Spacelift, env0, or plain GHA/GitLab pipelines.
- Detect only changed stacks (path filters) to keep pipelines fast.

---

## Part 2: 20 interview questions with model answers

**1. What is the difference between a root module and a child module?**
The root module is the directory where you run `terraform init/plan/apply`. It has the backend and provider config and owns a state file. A child module is any module called via a `module` block; it's reusable, has no backend, and ideally no provider blocks.

**2. Why shouldn't a reusable module contain a `provider` block?**
It ties the module to one region/account config, breaks `for_each`/`count` on the module (modules with their own provider blocks can't use them), and makes removing the module painful (the provider disappears along with the resources it needs to destroy). Instead declare `required_providers` and let the caller pass providers, including aliases.

**3. `count` vs `for_each`: which do you prefer and why?**
`for_each` for collections, because resources are addressed by key (`aws_iam_user.this["alice"]`). With `count`, removing an item in the middle shifts indexes and causes destroy/recreate. `count` is fine for a boolean on/off (`count = var.enabled ? 1 : 0`).

**4. How do you manage multiple environments: workspaces or directories?**
Directories (or Terragrunt) per env for production systems: separate backends/state, separate credentials/accounts, explicit differences in tfvars, easier review. CLI workspaces share the same code and backend config and are better for short-lived, identical copies (e.g. feature-branch environments).

**5. How do you store and lock state on AWS?**
S3 backend with versioning, SSE-KMS encryption, blocked public access and tight IAM; locking with S3 native lockfile (`use_lockfile = true`, TF 1.10+) or a DynamoDB table on older setups. Keep state buckets in a dedicated account and one key per stack/env.

**6. A plan shows a resource will be destroyed and recreated after you renamed it in code. How do you fix that?**
Add a `moved { from = aws_s3_bucket.old to = aws_s3_bucket.new }` block (or `module.x.aws_...`), re-plan and confirm "has moved" with no replace. The older way is `terraform state mv`. Keep `moved` blocks in the module for a few releases so all callers migrate.

**7. How do you bring existing manually-created AWS resources under Terraform?**
Use `import {}` blocks (TF 1.5+) with `terraform plan -generate-config-out=generated.tf` to scaffold HCL, then clean up and move it into modules; iterate until plan shows no changes. Legacy option: `terraform import` CLI. For bulk, tools like Terraformer/Former2 can help.

**8. How do you share outputs between separately-stated stacks?**
`terraform_remote_state` (easy but needs read on whole state), or better, publish values to SSM Parameter Store and read them with `data "aws_ssm_parameter"`, or look up by tags with data sources. This gives least privilege and loose coupling.

**9. What is drift and how do you detect and handle it?**
Drift is when real infrastructure differs from state/config, usually due to console changes. Detect with scheduled `terraform plan -detailed-exitcode` (exit 2 = changes) or `plan -refresh-only`; HCP Terraform has drift detection. Handle by reverting via apply, or codifying the change; prevent with read-only console access and SCPs.

**10. How do you handle secrets in Terraform?**
Don't put them in code or tfvars in git. Read from Secrets Manager/SSM at apply time, or let AWS generate them (`manage_master_user_password = true` for RDS). Mark variables/outputs `sensitive`. Remember state stores values in plaintext, so encrypt and restrict the state bucket. TF 1.10+ ephemeral resources/values and 1.11 write-only attributes keep secrets out of state.

**11. How do you version and distribute modules across teams?**
Separate repo or monorepo with SemVer tags, published to a private registry (HCP Terraform, GitLab, Artifactory) or consumed via git `?ref=vX.Y.Z`. Callers pin versions, Renovate opens upgrade PRs, CHANGELOG documents breaking changes.

**12. What goes in `.terraform.lock.hcl` and should it be committed?**
It pins exact provider versions and checksums chosen during `init`. Commit it in root modules for reproducible plans across laptops and CI; update deliberately with `terraform init -upgrade`. Don't rely on it for child modules.

**13. How do you test a Terraform module?**
Layers: fmt/validate/tflint, security scanners (checkov/trivy), policy-as-code (OPA/Sentinel) on plan JSON, `terraform test` with mock providers for fast unit tests, and integration tests (terraform test apply or Terratest) in a sandbox account that deploy, assert real behaviour, and destroy.

**14. Describe a Terraform CI/CD pipeline you'd build.**
On PR: fmt, validate, tflint, checkov, terraform test, plan per changed stack, plan comment on the PR. On merge: apply the reviewed plan with manual approval for prod. Auth through OIDC to assume an IAM role (no static keys), separate plan and apply roles, state locking to prevent concurrent applies, nightly drift detection.

**15. What do `prevent_destroy`, `create_before_destroy` and `ignore_changes` do?**
`prevent_destroy` makes any plan that would destroy the resource fail (good for RDS, state buckets). `create_before_destroy` builds the replacement first to avoid downtime (watch for unique-name conflicts). `ignore_changes` stops Terraform reverting attributes managed elsewhere, such as an ASG's `desired_capacity` changed by autoscaling.

**16. How do you deploy the same stack to multiple AWS accounts and regions?**
Per-account/region root configs (or Terragrunt) with provider `assume_role` into each account's deploy role; provider aliases for multi-region resources inside one config, passed to modules with `providers = {}`. For many accounts, AWS Organizations + Control Tower/AFT or a pipeline matrix.

**17. A teammate's apply crashed and the state is locked. What do you do?**
First confirm nobody is actually running (check CI jobs). Then `terraform force-unlock <LOCK_ID>`. Run `plan` to see if the crashed apply left partial resources, and reconcile. Restore from S3 versioning only if state is corrupted.

**18. What are `locals`, and when would you use a `dynamic` block?**
`locals` are named computed values (common tags, name prefixes) to avoid repetition. `dynamic` blocks generate repeated nested blocks from a collection, such as security group `ingress` rules from a variable list; use them sparingly as they hurt readability.

**19. What's the difference between `terraform plan -refresh-only`, `refresh`, and `-replace`?**
`plan/apply -refresh-only` updates state to match real infrastructure without changing resources (replaces the deprecated `terraform refresh`, which did it with no review). `-replace=ADDRESS` forces recreation of one resource (replaces `terraform taint`).

**20. How do you enforce standards (tagging, encryption, allowed instance types) across all teams?**
Bake defaults into shared modules; provider `default_tags` for tagging; variable `validation` rules; policy-as-code (OPA/Conftest, Sentinel, checkov custom policies) as blocking CI checks on plan JSON; plus AWS-side guardrails like SCPs, AWS Config rules and tag policies as a backstop.

---

### Bonus: answer to "monolithic state" scenario
Split into layered stacks (network, data, compute, apps) with separate backends. Migrate with `removed { lifecycle { destroy = false } }` in the old config and `import {}` blocks in the new one (or `state mv`), freeze applies, back up state, and confirm both plans show zero destroy/create. Protect the DB with `prevent_destroy` and move it to its own stack with restricted access.

---

## Part 3: Upgrading Terraform / changing modules without impacting live deployments

**Core idea:** nothing changes for a running environment until it deliberately opts in. Everything is pinned, every change goes through a reviewed plan that must show no destroys, and rollout is dev → stage → prod.

### A. Changing a shared module safely
1. **Consumers pin versions** (`?ref=v2.3.1` / `version = "2.3.1"`), so publishing a new version changes nothing by itself.
2. **SemVer + backward compatibility:** new variables get defaults that keep today's behaviour (`optional(bool, false)`); never rename/remove inputs or outputs in a minor release; deprecate first, remove in the next major.
3. **Protect resource addresses:** renames or `count` → `for_each` need `moved {}` blocks inside the module, kept for a few releases.
4. **Test before release:** `terraform test` / Terratest on `examples/`, plus an **upgrade test** (apply old version → switch to new → assert plan is empty or only expected changes).
5. **CHANGELOG + upgrade notes** for every major version.

### B. Rolling a new module version out
1. Bump the pin in **dev** first (Renovate/Dependabot PR).
2. CI posts `plan` on the PR; review for `destroy` / `-/+ replace`. Fail automatically if protected resources would be replaced (parse `terraform show -json`, or rely on `prevent_destroy` for RDS, state bucket, etc.).
3. Apply to dev, validate, then promote the **same version** to stage → prod, each with its own reviewed plan and an approval gate for prod.
4. **Rollback:** revert the pin to the previous tag and re-apply. S3 state versioning is the last-resort backup.

### C. Upgrading the Terraform CLI / AWS provider
1. **Pin everything:** `required_version = "~> 1.9.0"`, `aws = "~> 5.80"` in `versions.tf`; commit `.terraform.lock.hcl`; pin the TF version in CI (`setup-terraform`, `tfenv`).
2. **Read the upgrade guide/changelog**, especially for major provider versions (e.g. AWS v5 → v6: removed attributes, split resources).
3. **Go incrementally:** step through minor versions if far behind; clear all deprecation warnings on the current version first.
4. **Branch → `terraform init -upgrade` → `plan`.** Target "No changes" or only cosmetic in-place updates. Once a newer TF writes state, older versions can't read it, so upgrade CI and all users together.
5. **Back up state** (`terraform state pull > backup.tfstate` + S3 versioning), then roll out dev → stage → prod as in B.
6. **Tooling:** `tflint` for deprecated syntax; Renovate for small, frequent provider bumps instead of big-bang upgrades.

### Safety nets
- `prevent_destroy` on stateful resources; `create_before_destroy` where replacement is unavoidable.
- OPA/Conftest policy in CI that blocks plans deleting certain resource types.
- Nightly drift detection so the baseline is clean before you upgrade.
- Small, frequent upgrades rather than one jump a year.

### Interview one-liner
"Modules are SemVer-versioned and pinned by consumers. Changes are backward compatible, with `moved` blocks for refactors, and tested including an upgrade-path test. Rollout goes dev → stage → prod with a reviewed plan that must show no unexpected replacements. TF and provider versions are pinned with a lock file and upgraded incrementally on a branch with state backed up, and rollback is just reverting the pin."

---

## Part 4: Running Terraform in CI/CD

### Approaches
1. **Generic CI pipeline** (GitHub Actions, GitLab CI, Jenkins, Azure DevOps, CodePipeline/CodeBuild): you script init/plan/apply yourself. Most flexible, most common in interviews.
2. **PR-automation tools** (Atlantis, Digger): comment `atlantis plan` / `atlantis apply` on a PR; plans run in PR, apply before merge, with locking per directory.
3. **Managed Terraform platforms** (HCP Terraform/Terraform Cloud, Spacelift, env0, Scalr): VCS-driven runs, remote state, policy (Sentinel/OPA), drift detection, RBAC, cost estimation out of the box.
4. **GitOps / Kubernetes-native** (Crossplane, Flux tofu-controller): continuous reconciliation, for teams already running everything via K8s.

### Standard pipeline stages
| Trigger | Stages |
|---|---|
| Pull request | checkout → setup pinned TF → `fmt -check` → `init` → `validate` → `tflint` → checkov/trivy → `terraform test` → `plan -out=tfplan` → post plan to PR → policy check (OPA/Conftest/Sentinel) → (optional) Infracost |
| Merge to main | `init` → `plan -out=tfplan` (or reuse PR plan artifact) → manual approval (stage/prod) → `apply tfplan` |
| Schedule (nightly) | `plan -detailed-exitcode` on every stack → alert on exit code 2 (drift) |

### Sample: GitHub Actions with OIDC
```yaml
name: terraform
on:
  pull_request:
    paths: ["envs/prod/network/**"]
  push:
    branches: [main]
    paths: ["envs/prod/network/**"]

permissions:
  id-token: write      # for OIDC
  contents: read
  pull-requests: write

jobs:
  plan:
    runs-on: ubuntu-latest
    defaults: { run: { working-directory: envs/prod/network } }
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::111122223333:role/tf-plan-readonly
          aws-region: ap-south-1
      - uses: hashicorp/setup-terraform@v3
        with: { terraform_version: 1.9.8 }
      - run: terraform fmt -check -recursive
      - run: terraform init -input=false
      - run: terraform validate
      - run: tflint --recursive
      - run: checkov -d .
      - run: terraform plan -input=false -lock-timeout=5m -out=tfplan
      - uses: actions/upload-artifact@v4
        with: { name: tfplan, path: envs/prod/network/tfplan }

  apply:
    if: github.ref == 'refs/heads/main'
    needs: plan
    runs-on: ubuntu-latest
    environment: prod          # GitHub environment with required reviewers = approval gate
    defaults: { run: { working-directory: envs/prod/network } }
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::111122223333:role/tf-apply
          aws-region: ap-south-1
      - uses: hashicorp/setup-terraform@v3
        with: { terraform_version: 1.9.8 }
      - uses: actions/download-artifact@v4
        with: { name: tfplan, path: envs/prod/network }
      - run: terraform init -input=false
      - run: terraform apply -input=false tfplan
```

### Best practices
**Security / auth**
- OIDC federation (GitHub/GitLab → `AssumeRoleWithWebIdentity`); no long-lived access keys.
- Separate roles: read-only **plan** role for PRs, **apply** role only on protected branch/environment; trust policy restricted to repo + branch/environment.
- Humans read-only in prod; only the pipeline applies (break-glass role for emergencies).
- Never print secrets; `sensitive` vars; encrypted, access-restricted state bucket.

**Correctness / safety**
- **Apply exactly the reviewed plan** (`plan -out` → artifact → `apply tfplan`); plan file is tied to state, so if state changed, apply fails and you re-plan.
- `-input=false`, `-lock-timeout`, and serialize runs per stack (concurrency groups) to avoid lock fights.
- Manual approval gates for stage/prod (GitHub Environments, GitLab protected environments, Jenkins input step).
- Policy as code blocks dangerous plans (deletes of RDS/S3, public resources, untagged resources).
- Promote the same code/module version dev → stage → prod.

**Reproducibility**
- Pin TF version (setup step / `.terraform-version`), provider versions, commit `.terraform.lock.hcl`, pinned runner image.
- Cache provider plugins (`TF_PLUGIN_CACHE_DIR`) for speed.

**Scale / structure**
- One pipeline job per stack/env; run only changed directories (path filters, or tools like Atlantis/Terragrunt `run-all` with dependency order).
- Matrix jobs for multi-account / multi-region.
- Plan output posted to PR (use `terraform show -no-color tfplan`), optionally Infracost cost diff.

**Operations**
- Nightly drift detection with alerts.
- Notifications (Slack/Teams) on apply success/failure.
- Keep pipeline logs and plan artifacts for audit.
- Documented rollback: revert commit → pipeline re-applies previous config.

### Interview one-liner
"PRs run fmt, validate, tflint, security scans, tests and a plan that's posted for review with policy checks. On merge, the saved plan is applied through a protected environment with manual approval for prod. Credentials come from OIDC-assumed IAM roles split into plan and apply, versions are pinned with the lock file, runs are serialized per stack with state locking, and a nightly plan detects drift."
