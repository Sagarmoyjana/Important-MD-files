# Scenario: Provision 100 Terraform projects in 2 days

## 0. Clarify first (say this in the interview)
- Are the 100 projects **similar** (same pattern, different inputs: accounts, teams, apps) or all different?
- Target: same account or 100 AWS accounts? Regions? Dependencies between projects?
- Do the modules already exist and are they tested? What counts as "working" (health checks, connectivity, app reachable)?
- Service quotas and API rate limits (VPCs, EIPs, NAT GWs, EKS clusters per region/account).

Answer pattern: **"Don't write 100 projects; write 1 tested template + 100 input files, then automate and verify at scale."**

## 1. Approaches

### A. Template + config-driven generation (core idea)
- Build/reuse **versioned, tested modules** (vpc, iam, eks/ecs, rds, s3...).
- One **root template** (or Terragrunt `terragrunt.hcl`) per project type.
- Each project = a small **input file** (`projects/<name>.yaml` or `.tfvars`), maybe generated from a spreadsheet/CMDB.
- Generate directories/backends with a script (cookiecutter, Python/Jinja, or Terragrunt `generate` blocks), each with its **own state key** (`projects/<name>/terraform.tfstate`).

### B. Orchestration options
| Option | How | When |
|---|---|---|
| **Terragrunt** | `terragrunt run-all plan/apply` (`--terragrunt-parallelism N`), `dependency` blocks for ordering, DRY backend/provider via `include` | Many similar stacks, need dependency ordering |
| **CI matrix** | GitHub Actions/GitLab matrix over project list, `max-parallel` to throttle | Already pipeline-driven; good audit trail |
| **HCP Terraform / Spacelift / env0** | Create workspaces via the `tfe` provider/API (workspaces-as-code), VCS-driven runs, run triggers for dependencies | Org already uses a platform; want RBAC, policies, drift |
| **Single root with `for_each` over a module** | `module "project" { for_each = local.projects ... }` | Only if projects are tiny and tightly related; one huge state is risky (blast radius, slow plans), so generally avoid for 100 |
| **AWS Account Factory for Terraform (AFT)** | Account requests as code | If each "project" is a new AWS account |

### C. Execution plan for 2 days
**Day 1 (morning): foundation**
- Freeze module versions; run module tests (`terraform test`/Terratest) on one example.
- Bootstrap backend (S3 + locking), OIDC/CI roles, per-account deploy roles.
- Check and raise **service quotas** in advance (takes time!).
- Generate all 100 project configs from the input sheet; validate inputs (schema/`validation` blocks).

**Day 1 (afternoon): pilot**
- Deploy **1 → 5 projects** (canary) end-to-end, including verification tests. Fix issues in the template, not per project.

**Day 1 evening / Day 2: waves**
- Run in **waves** (e.g. 10 → 25 → 60) with controlled parallelism (10–20 concurrent) to stay under API rate limits.
- Respect dependency order: shared/network first → data → compute → apps.
- Plan all → automated plan review (policy checks: no destroys, required tags, no public resources) → apply.
- Collect results into a status report (success/failed/retry).

**Day 2 (end): verify & hand over**
- Full verification suite, drift check, docs/outputs, fix stragglers.

## 2. Ensuring everything is provisioned and working

### Before apply
- `fmt`, `validate`, `tflint`, checkov/trivy on generated code.
- `plan` for all 100; parse `terraform show -json` to confirm expected counts of create, **zero** destroy/replace.
- Policy as code (OPA/Conftest/Sentinel): tagging, encryption, allowed instance types, regions.
- Variable validation and `precondition` blocks catch bad inputs early.

### During apply
- `-input=false`, `-lock-timeout`, parallelism throttle, retries for transient AWS errors (throttling, eventual consistency).
- Capture per-project logs and exit codes; failed projects go to a retry queue, not block the rest.
- `postcondition` blocks assert critical attributes right after create.

### After apply (proving it works)
1. **Terraform-level:** re-run `plan -detailed-exitcode` on every project; exit code **0** = state matches reality (no drift/partial apply). Exit 2 = investigate.
2. **Native `check {}` blocks** (TF ≥1.5): health assertions like HTTP 200 from an ALB endpoint, run on every plan/apply.
3. **Automated smoke/integration tests:** Terratest, `terraform test` with `command = apply`, or scripts (pytest + boto3) that check: instances running, target groups healthy, DB reachable, DNS resolves, S3 encryption on, IAM role assumable.
4. **AWS-side validation:** AWS Config rules / Security Hub for compliance, CloudWatch alarms & synthetic canaries for availability, Resource Groups/tag inventory to confirm all expected resources exist (count by `Project` tag vs expected).
5. **Reconciliation report:** expected (input sheet) vs actual (outputs/state/tags), per project status table: plan OK / apply OK / tests OK / drift-free.
6. **Ongoing:** nightly drift detection, alerts.

## 3. Risks and mitigations
| Risk | Mitigation |
|---|---|
| AWS API throttling | Limit parallelism, provider `retry_mode`/`max_retries`, waves |
| Service quota hit | Pre-request quota increases on day 1 |
| One bad template breaks all 100 | Canary first, fix template, re-generate |
| Partial failures | Per-project state, idempotent re-run, retry queue |
| Cross-project dependencies | Terragrunt `dependency` / run triggers / ordered waves |
| Blast radius / state contention | One state per project, separate keys, locking |
| Secrets/credentials | OIDC roles, Secrets Manager, no keys in code |

## 4. Interview one-liner
"I'd standardise on tested, versioned modules and one template, generate the 100 projects from input files each with its own state, and orchestrate with Terragrunt run-all or a CI matrix in throttled waves after a canary. Every plan passes policy checks with zero destroys, and after apply I verify with a clean `plan -detailed-exitcode`, `check` blocks and automated smoke tests, AWS Config, and a reconciliation report of expected vs actual per project."
