<p align="center"><img src="assets/banner.svg" alt="Terraform: Adopt the Bucket Nobody Documented" width="100%"></p>

| | |
|-|-|
| **Time** | 75-90 min |
| **Cost** | free (S3 pennies) |
| **You need** | An AWS administrator user (the IAM lab), the AWS CLI v2, Terraform 1.10 or newer, git and a terminal |

> [!TIP]
> **Read this the day before:** [`before.pdf`](before.pdf) is one page with the problem, the steps, the key ideas and the traps of this lab. It takes five minutes.

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission. A word in angle brackets in a command, like `<handle>` or `<id>`, is a placeholder: replace it, brackets included, with your own value.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

**In short:** an S3 bucket was created by hand, with no safety settings and no code. You bring it under Terraform without losing a file, make it safe one setting at a time, and catch a colleague who changes it behind your back.

| You start with | You finish with |
|----------------|-----------------|
| a hand-made bucket with customer data, no versioning, no rules, and a `main.tf` with `TODO`s | the same bucket managed by Terraform, with public access blocked, versioning, encryption, a lifecycle rule and HTTPS-only, and a clean teardown |

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=0fe70eab" width="640" alt="Code, state and the real bucket: the bucket is adopted into state, then the plan shows no changes"></p>

An audit flagged a marketing bucket: three months of customer click data, no owner, no versioning, no rules, created by hand. Your senior engineer: *"Find out what it holds and take it over."* Making a new bucket and copying the data would break every link to the old one, so you **adopt** the existing bucket with an `import` block instead.

> [!IMPORTANT]
> **Your mission**
> - Bring the existing bucket under Terraform with an `import` block, **without replacing it**
> - Make it safe in code: public access blocked, versioning, encryption, a lifecycle rule and HTTPS-only
> - Read a plan like a contract before you apply it
> - Detect and undo drift, then tear it all down and prove it

**Time:** 75-90 min | **Cost:** free (S3 pennies) | **You need:** an AWS administrator user, the AWS CLI v2, Terraform 1.10 or newer, git and a terminal. Everything here uses `us-east-1`.

> [!NOTE]
> **Note** You share one AWS account with your whole class. Your **handle** (your IAM user name in lowercase; `.lab/handle.sh` prints it) is part of the bucket name and a `student` tag on everything Terraform creates. The provided `data "external"` block in `terraform/main.tf` reads it for you. The checks and the teardown only look at your own bucket.


<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Words you will meet

| Word | In plain words |
|------|----------------|
| **Terraform** | you describe the infrastructure you want in text files, and Terraform makes AWS match |
| **resource** | one thing Terraform manages, such as a bucket. `resource "aws_s3_bucket" "exports" {...}` |
| **state** | Terraform's notebook of what it built. It compares the notebook, your code and the real world |
| **plan / apply** | `plan` shows what would change without changing anything; `apply` does it |
| **import** | tell Terraform "this thing that already exists is the one in my code", so it adopts instead of creating |
| **drift** | the real world no longer matches the code, because somebody changed it by hand |
| **lifecycle rule** | an automatic rule on the bucket, such as "delete objects after 30 days" |

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - Meet the bucket

1. **Fork** this repository and clone it.

Before you start, check your tools (the Day 4 lesson shows how to install Terraform):

```bash
terraform version   # 1.10 or newer
aws sts get-caller-identity
```

If `terraform` is not found, the lab's check scripts will stop with "Terraform is not installed". Install it first.

2. Create the old bucket:

```bash
./setup.sh
```

Run it **without** `sudo`.

It creates `clippy-exports-<your handle>-<your account id>` with three customer files under `exports/`. Look at it in the console and with the CLI: what does it have, and what is missing?

```bash
B=clippy-exports-$(.lab/handle.sh)-$(aws sts get-caller-identity --query Account --output text)
aws s3api get-bucket-versioning --bucket $B
aws s3api get-public-access-block --bucket $B
aws s3api get-bucket-lifecycle-configuration --bucket $B
aws s3 ls s3://$B/exports/
```

Several of these commands fail with an error. An error is information: say in one sentence what each one means.

3. Open `terraform/main.tf` with `nano terraform/main.tf` (`Ctrl+O`, `Enter` saves, `Ctrl+X` closes). The provider and the bucket name are written for you; everything else is `TODO`.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - Adopt it (the plan is a contract)

<p align="center"><img src="assets/gifs/recon.gif?v=ebff21d7" width="640" alt="Terminal recording: the undocumented bucket with three customer exports, no versioning, and the NoSuchTagSet error proving it has no tags"></p>

Add an `import` block and a matching `aws_s3_bucket` resource named `exports`:

```hcl
import {
  to = aws_s3_bucket.exports
  id = local.bucket
}
```

```bash
cd terraform
terraform init
terraform plan
```

Read the plan **before** anything else. It must say `1 to import` and `0 to destroy`. If it wants to *replace* the bucket, stop: that would try to delete a bucket with customer files in it. Find out why.

> [!NOTE]
> **Think** The plan says `update in-place` for the bucket even though you wrote almost nothing. What is it changing? (Look at the tags: where do they come from?)

<details>
<summary>Show the resource block that goes with the import</summary>

```hcl
resource "aws_s3_bucket" "exports" {
  bucket = local.bucket
}
```

The `import` block says *which real bucket*, the `resource` block says *what the code says about it*. Both use the same name `exports`.

</details>

Apply it (`terraform apply`). Check that the three files are still there. The bucket is now in your state file.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 - Harden it, one setting at a time

In AWS provider v6 each S3 setting is its own resource. The first one, the public access block, is in `main.tf` as a commented example: remove the `#` at the start of its lines, then write the others the same way (`bucket = aws_s3_bucket.exports.id` in each). Run `terraform plan` after **each** one so you see what it promises:

| Resource | Setting |
|----------|---------|
| `aws_s3_bucket_public_access_block` | all four options `true` |
| `aws_s3_bucket_versioning` | `Enabled` |
| `aws_s3_bucket_server_side_encryption_configuration` | `AES256` |
| `aws_s3_bucket_lifecycle_configuration` | one rule: expire objects under the prefix `exports/` after **30 days**, and expire **noncurrent** versions after **30 days** |
| `aws_s3_bucket_policy` | `Deny` every request where `aws:SecureTransport` is `false` |

<details>
<summary>Show a hint for the two hardest resources (lifecycle and HTTPS-only policy)</summary>

```hcl
resource "aws_s3_bucket_lifecycle_configuration" "exports" {
  bucket     = aws_s3_bucket.exports.id
  depends_on = [aws_s3_bucket_versioning.exports]

  rule {
    id     = "expire-exports"
    status = "Enabled"
    filter {
      prefix = "exports/"
    }
    expiration {
      days = 30
    }
    noncurrent_version_expiration {
      noncurrent_days = 30
    }
  }
}

resource "aws_s3_bucket_policy" "https_only" {
  bucket     = aws_s3_bucket.exports.id
  depends_on = [aws_s3_bucket_public_access_block.exports]

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Sid       = "DenyInsecureTransport"
      Effect    = "Deny"
      Principal = "*"
      Action    = "s3:*"
      Resource  = [aws_s3_bucket.exports.arn, "${aws_s3_bucket.exports.arn}/*"]
      Condition = { Bool = { "aws:SecureTransport" = "false" } }
    }]
  })
}
```

Versioning needs `versioning_configuration { status = "Enabled" }` and encryption needs `rule { apply_server_side_encryption_by_default { sse_algorithm = "AES256" } }`. This code is valid Terraform, but you still have to read the plan before you apply it.

</details>

Notes: `depends_on` sets the **order**, nothing more. The lifecycle resource is created after versioning, and the policy after the public access block, because otherwise AWS can reject one of the two calls with a conflict. It is not a condition ("no versioning, no rule"): Terraform still checks each resource on its own against the real bucket. When Terraform says "Conflict" or "OperationAborted", that is an order you did not write down.

> [!NOTE]
> **Think** Why does the lifecycle rule need a *noncurrent* version rule as well? What would happen to your storage bill after a year if it only expired current versions?

> [!NOTE]
> **Think** The policy denies plain HTTP. Which of your own commands would stop working if you had denied HTTPS instead of HTTP?

Add an `output "bucket_name"`. Run `terraform apply`. Then:

```bash
terraform plan
```

It must say **No changes**. That sentence is the goal of Infrastructure as Code: the code and the real world agree.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - A colleague "fixed something"

```bash
./drift.sh
```

Somebody switched things in the console (versioning off, rule gone). You were not told. Run `terraform plan` and read it: it shows **exactly** what changed and what Terraform would do about it. Do not apply yet.

> [!NOTE]
> **Think** In a real company, how would you find out *who* changed it and when? (AWS has a service for exactly this question.) And how would you stop people from changing it by hand?

Now `terraform apply` and make the plan clean again.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 4 - State is not a secret store, but treat it like one

Look at `terraform/terraform.tfstate`. Find the bucket in it. This file now describes your infrastructure in detail, and (for other resources) sometimes holds passwords. Check `git status`: it must not be tracked.

> [!NOTE]
> **Think** The state file sits on your laptop. Your colleague has the same repository. What happens when you both run `terraform apply`? (The next lab fixes this.)

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 5 - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=48896686" width="640" alt="Terminal recording: verify.sh ending with ALL CHECKS PASSED 17 of 17 after Terraform adopted and hardened the bucket"></p>

```bash
./verify.sh
```

It checks your code, then reads the **real bucket**: that your three customer files are untouched, every protection, and that `terraform plan` finds nothing to change. Fix what is red and run it again until it ends with **ALL CHECKS PASSED**.

> [!TIP]
> **Stuck?** `BucketAlreadyOwnedByYou` on apply: you wrote the resource without the `import` block. `Conflict: A conflicting conditional operation` on the lifecycle or policy: add the `depends_on`. `terraform plan` shows changes after apply: you changed something by hand, or the lifecycle prefix differs.

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=db450605" width="640" alt="Terminal recording: teardown.sh destroying six resources, then verify-teardown.sh ending with TEARDOWN VERIFIED 2 of 2"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `./teardown.sh`. It runs `terraform destroy`, which needs the bucket emptied first (all versions): read what the script does. The bucket and its files are deleted. Code and answers stay.

Then run the proof:

```bash
./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `terraform/` with your `.tf` files (no state, no `.terraform/`)

**Questions to answer**

1. Paste the plan that hardened the bucket (public access block, versioning, encryption, lifecycle rule, TLS-only policy). Why did it say `update in-place` and not `replace`? What would `replace` have done to the files?
2. Paste the `terraform plan` that detected drift after `./drift.sh` changed the bucket, and the apply that fixed it. Who changed what, and how would you find out in a real company?
3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.
4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->
