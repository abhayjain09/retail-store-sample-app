# Demo: AI agents that fix Terraform security issues, running on EKS

**In one line:** Claude Code runs as pods in our EKS cluster. We give it vulnerable Terraform, it fixes
the issues, and an independent checker (plain code, not AI) proves the result is clean.

- Two modes: **single agent** (security groups only) and **multi-agent** (an orchestrator plus 3 specialist
  workers for network, S3 and IAM, running as separate Kubernetes Jobs).
- The model is `claude-haiku-5-5` through the KodeKloud AI gateway. The single-agent run below took
  **34 seconds and cost under 1 cent**.
- The original files are never modified. Fixes land in a separate output folder with a report.

---

## 1. Full flow

### 1a. Components

```mermaid
flowchart LR
  subgraph AWS["AWS account"]
    EC2["EC2 build host<br/>ec2-build.sh"] -->|build + push| ECR[("Amazon ECR<br/>claude-poc:2.1.326-multi")]
    subgraph EKS["EKS cluster / namespace claude-poc (Pod Security: restricted)"]
      CLI["claude-cli pod<br/>Deployment"]
      ONE["claude-oneshot pod<br/>Job"]
      ORCH["Orchestrator pod<br/>Job + scoped ServiceAccount"]
      WN["Network worker<br/>Job, no K8s token"]
      WS["Storage worker<br/>Job, no K8s token"]
      WI["IAM worker<br/>Job, no K8s token"]
      SEC[["Secret claude-api<br/>gateway token"]]
      CM[["ConfigMaps<br/>code, input, task, result, output"]]
      ORCH -->|creates Jobs + task ConfigMaps| WN & WS & WI
      ORCH -->|reads worker logs| WN & WS & WI
    end
    ECR -->|image pull| EKS
  end
  LAP["Laptop<br/>kubectl + scripts"] -->|"kubectl exec / cp / apply"| EKS
  CLI & ONE & ORCH & WN & WS & WI -->|"HTTPS /v1/messages"| GW["KodeKloud AI gateway<br/>claude-haiku-5-5"]
```

### 1b. Multi-agent run: who talks to whom, and every LLM call

```mermaid
sequenceDiagram
  autonumber
  participant L as Laptop
  participant K as Kubernetes API
  participant O as Orchestrator pod
  participant N as Network worker
  participant S as Storage worker
  participant I as IAM worker
  participant G as KodeKloud gateway (LLM)

  L->>K: ConfigMaps (code + Terraform input), orchestrator Job
  K->>O: start pod
  O->>G: LLM call 1: plan agent reads all files, routes each finding to one worker
  G-->>O: plan.json + 3 work orders
  O->>K: task ConfigMap + Job per worker
  par in parallel
    K->>N: start (work order + files)
    N->>G: LLM calls: fix security group ingress
  and
    K->>S: start
    S->>G: LLM calls: fix S3 ACL, public access block, encryption
  and
    K->>I: start
    I->>G: LLM calls: replace IAM wildcards with least privilege
  end
  N-->>O: diff + findings (pod log)
  S-->>O: diff + findings (pod log)
  I-->>O: diff + findings (pod log)
  O->>O: git 3-way merge (a conflict goes to an LLM merge agent)
  O->>O: independent verifier (Python, no AI)
  opt verifier still failing (up to 2 retries)
    O->>K: re-dispatch ONLY the failing worker, with the exact failure lines
  end
  O->>G: LLM call: report agent writes REMEDIATION_REPORT.md
  O->>K: output ConfigMap
  K-->>L: fixed files + report + verifier result
```

| Step | AI or code? | What it does |
|---|---|---|
| Plan, workers, merge conflicts, report | **AI** (LLM through the gateway) | Judgement: find issues, write fixes, explain them |
| Dispatch, collect, merge, verify, retry | **Code** (bash + Python) | Everything that touches Kubernetes or decides pass/fail |

---

## 2. Single agent: real result

Input: [samples/terraform/](samples/terraform). Output: [output/](output) (with [REMEDIATION_REPORT.md](output/REMEDIATION_REPORT.md)).

**Command**

```bash
./remediate.sh
```

**Before:** the verifier finds 7 security groups open to the internet.

```
FAIL  [network] main.tf:35 aws_security_group.web ingress: cidr_blocks = ["0.0.0.0/0"]
FAIL  [network] main.tf:43 aws_security_group.web ingress: cidr_blocks      = ["0.0.0.0/0"]
FAIL  [network] main.tf:44 aws_security_group.web ingress: ipv6_cidr_blocks = ["::/0"]
FAIL  [network] security_groups.tf:13 aws_security_group_rule.rdp_in: cidr_blocks       = ["0.0.0.0/0"]
FAIL  [network] security_groups.tf:24 aws_vpc_security_group_ingress_rule.postgres_in: cidr_ipv4         = "0.0.0.0/0"
FAIL  [network] security_groups.tf:31 aws_vpc_security_group_ingress_rule.all_ipv6_in: cidr_ipv6         = "::/0"
FAIL  [network] security_groups.tf:40 aws_security_group_rule.admin_in uses var.admin_cidr, whose default is open (variables.tf:10)
RESULT: FAIL (7 failure(s))
```

**What the agent changed**

| # | File | Resource | Port | Before | After | Severity |
|---|---|---|---|---|---|---|
| 1 | main.tf | `aws_security_group.web` (SSH) | 22 | `0.0.0.0/0` | `10.13.32.0/23` | CRITICAL |
| 2 | main.tf | `aws_security_group.web` (HTTPS) | 443 | `0.0.0.0/0` | `10.13.32.0/23` | HIGH |
| 3 | main.tf | `aws_security_group.web` (HTTPS, IPv6) | 443 | `::/0` | line removed (no approved IPv6 range) | HIGH |
| 4 | security_groups.tf | `aws_security_group_rule.rdp_in` | 3389 | `0.0.0.0/0` | `10.13.32.0/23` | CRITICAL |
| 5 | security_groups.tf | `aws_vpc_security_group_ingress_rule.postgres_in` | 5432 | `0.0.0.0/0` | `10.13.32.0/23` | CRITICAL |
| 6 | security_groups.tf | `aws_vpc_security_group_ingress_rule.all_ipv6_in` | all | `::/0` | `cidr_ipv4 = 10.13.32.0/23` | CRITICAL |
| 7 | variables.tf | `variable.admin_cidr` (used by port 8443 rule) | 8443 | default `0.0.0.0/0` | default `10.13.32.0/23` | HIGH |

Kept on purpose: the 2 **egress** rules (outbound to `0.0.0.0/0` is allowed by policy).
Finding 7 is the tricky one. The rule only says `var.admin_cidr`, so the agent traced it to the variable and fixed it there.

**Example: before → after** (`security_groups.tf`)

```diff
 resource "aws_security_group_rule" "rdp_in" {
   type              = "ingress"
   from_port         = 3389
   to_port           = 3389
   protocol          = "tcp"
-  cidr_blocks       = ["0.0.0.0/0"]
+  # remediated: was "0.0.0.0/0", internet ingress not allowed
+  cidr_blocks       = ["10.13.32.0/23"]
   security_group_id = aws_security_group.web.id
 }
```

```diff
 variable "admin_cidr" {
   type        = string
   description = "CIDR allowed to reach the admin port"
-  default     = "0.0.0.0/0"
+  # remediated: was "0.0.0.0/0", internet ingress not allowed
+  default     = "10.13.32.0/23"
 }
```

**After:** the independent verifier passes.

```
PASS  [general] no issues
PASS  [network] no issues
PASS  [storage] no issues
PASS  [iam] no issues
INFO  [network] 10.13.32.0/23 used 7 time(s)
INFO  [network] left as-is (egress): main.tf:54 aws_security_group.web egress: cidr_blocks = ["0.0.0.0/0"]
INFO  [network] left as-is (egress): security_groups.tf:52 aws_vpc_security_group_egress_rule.db_out: cidr_ipv4         = "0.0.0.0/0"
RESULT: PASS (0 failure(s))
```

| Agent result | Turns | Time | Cost |
|---|---|---|---|
| `DONE: 4 files scanned, 7 findings, 7 fixed` | 12 | 34 s | $0.0087 |

The agent also flagged things it did **not** change, because they were outside its scope:
- After the fix, the former IPv6 rule allows all ports from the whole VPC. That's within policy but broad.
- `terraform fmt` and `validate` should still run in CI before merging.

---

## 3. Multi-agent: 3 vulnerability types, 4 agents

Input: [samples/terraform-multi/](samples/terraform-multi): 9 planted issues across 3 categories.

| Worker | Planted issues |
|---|---|
| network | SSH 22 open; HTTPS 443 open over IPv4 + IPv6; PostgreSQL 5432 open |
| storage | logs bucket ACL `public-read`; public access block with all 4 protections `false`; no encryption |
| iam | app policy `Action "*"` on `Resource "*"`; CI policy `s3:*` on `*`; `iam:PassRole` on any role |

Clean resources that must stay unchanged: the egress rule, the already-private `artifacts` bucket, and `outputs.tf`.

**Before:** the verifier finds 12 failures, tagged by the worker that owns each one.

```
FAIL  [network] network.tf:20 aws_security_group.web ingress: cidr_blocks = ["0.0.0.0/0"]
FAIL  [network] network.tf:29 aws_security_group.web ingress: cidr_blocks      = ["0.0.0.0/0"]
FAIL  [network] network.tf:30 aws_security_group.web ingress: ipv6_cidr_blocks = ["::/0"]
FAIL  [network] network.tf:55 aws_vpc_security_group_ingress_rule.postgres_in: cidr_ipv4         = "0.0.0.0/0"
FAIL  [storage] storage.tf:9 aws_s3_bucket_acl.logs acl = "public-read" (public ACL)
FAIL  [storage] storage.tf:13 aws_s3_bucket_public_access_block.logs: not true: block_public_acls, block_public_policy, ignore_public_acls, restrict_public_buckets
FAIL  [storage] storage.tf:2 aws_s3_bucket.logs: no aws_s3_bucket_server_side_encryption_configuration
FAIL  [iam] iam.tf:21 aws_iam_policy.app_logs wildcard action "*"
FAIL  [iam] iam.tf:22 aws_iam_policy.app_logs Resource "*"
FAIL  [iam] iam.tf:31 aws_iam_policy_document.ci_upload wildcard action "s3:*"
FAIL  [iam] iam.tf:32 aws_iam_policy_document.ci_upload Resource "*"
FAIL  [iam] iam.tf:50 aws_iam_role_policy.app_pass_role Resource "*"
RESULT: FAIL (12 failure(s))
```

**Planning (real, from the first run):** the orchestrator found all 9 and routed them correctly.

```
orchestrator: plan -> network=3 storage=3 iam=3 (PLANNED: 9 findings (network=3, storage=3, iam=3))
orchestrator -> network: work order sent (attempt 1, configmap task-...-network-1, job w-...-network-1)
orchestrator -> storage: work order sent (attempt 1, ...)
orchestrator -> iam: work order sent (attempt 1, ...)
orchestrator: waiting for 3 worker(s) in parallel: network storage iam
```

**After:** *pending.* The first run stopped at the collect step because of a script bug, which is now fixed. Run
`KEEP=1 ./remediate-multi.sh` and this section can be filled from `output-multi/` (diff, report, verifier result).

**Command**

```bash
KEEP=1 ./remediate-multi.sh
kubectl get jobs,configmaps -n claude-poc -l run=<run-id>    # show the agents and their messages
```

---

## 4. Live demo script (about 10 minutes)

1. **Pods are running:** `kubectl get pods -n claude-poc -o wide`
2. **Ask a question from the laptop:** `./ask.sh "In one sentence, what is a Kubernetes pod?"`
3. **Show the vulnerable code:** open [samples/terraform/security_groups.tf](samples/terraform/security_groups.tf)
4. **Single agent:** `./remediate.sh`, then walk through the diff and the `RESULT: PASS` line
5. **Open the report:** [output/REMEDIATION_REPORT.md](output/REMEDIATION_REPORT.md)
6. **Multi-agent:** `KEEP=1 ./remediate-multi.sh`, and watch the live orchestrator log as work orders go out and workers reply
7. **Show the agents as Kubernetes objects:** `kubectl get jobs,configmaps -n claude-poc -l run=<run-id>`
8. **Interactive, if time allows:** `kubectl exec -it -n claude-poc deploy/claude-cli -- claude`

---

## 5. Guardrails

| Risk | Control |
|---|---|
| Agent runs commands or reaches the internet | Agents get only file tools (Read/Write/Edit/Glob/Grep). Bash and web tools are disabled |
| Agent changes the cluster | Only the orchestrator **script** holds a K8s token, scoped to Jobs/ConfigMaps/logs in one namespace. Workers have none |
| Agent claims success wrongly | Pass/fail comes from an independent verifier written in plain Python |
| Original code damaged | Input is copied in and made read-only. Output goes to a separate folder |
| Pods escalate privileges | Namespace enforces Pod Security `restricted`: non-root, no privilege escalation, all capabilities dropped |
| Key leakage | Key only in a K8s Secret, never in files, images or logs |

**Known PoC gaps (next steps):** no NetworkPolicy limiting egress to the gateway; the key sits in a K8s Secret
(move it to AWS Secrets Manager with External Secrets); no `terraform validate` in the loop; output is a folder,
not a pull request (next: open a PR in the real repo automatically).
