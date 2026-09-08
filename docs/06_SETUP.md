# 06 — Setup, from scratch

### Everything you personally need to do. Verified against your machine on 17 Aug 2026.

> Claude cannot create accounts, IAM users, or handle access keys. Everything in this document is
> yours to do. Each step ends with a command that proves it worked — if the check passes, move on.
>
> Companion to [05_AWS_ARCHITECTURE.md](05_AWS_ARCHITECTURE.md) (what and why). This is *how*.

---

## 0. What you already have — verified, skip these

I checked. These are done and need no action:

| | Status |
|---|---|
| Node 22.23.2 via fnm, npm 10.9.8 | ✅ `.nvmrc` auto-selects on `cd` |
| AWS CLI v2.34.15 | ✅ installed |
| Docker 29.6.1 | ✅ installed (needed at Phase 15) |
| Homebrew 6.0.18 | ✅ installed |
| AWS account + credentials | ✅ IAM user `cost-intel-user`, region `us-east-1` |
| AWS S3 access | ✅ can list buckets (4 exist from other projects) |
| **Bedrock** | ⚠️ **partially working — see §1.5 below** |

### ⚠️ Bedrock: Haiku is blocked by an account billing issue

Verified 17 Aug 2026 by invoking every ACTIVE Claude inference profile in `ap-south-1`.

**Working today (4):**

```
apac.anthropic.claude-3-5-sonnet-20241022-v2:0     ← cheapest working
apac.anthropic.claude-3-7-sonnet-20250219-v1:0
global.anthropic.claude-sonnet-4-5-20250929-v1:0
global.anthropic.claude-sonnet-4-6
```

**Blocked — every Haiku variant:**

```
global.anthropic.claude-haiku-4-5-...  ->  aws-marketplace:Subscribe not authorised
apac.anthropic.claude-3-haiku-...      ->  INVALID_PAYMENT_INSTRUMENT
```

**Root cause: the AWS account has no valid payment instrument.** Anthropic models on Bedrock are
delivered through an AWS Marketplace subscription. Models *already* subscribed keep working; any
model needing a *new* subscription cannot complete it without a payment method on file. **AWS credits
do not remove this requirement** — credits are applied against a bill, but a valid card must still
exist for Marketplace subscriptions to be created.

> A note on how this was found: the very first Haiku 4.5 invoke *succeeded*, then the same call
> failed minutes later. The first call initiated the Marketplace subscription, which then failed to
> complete. Treat a single successful Bedrock call as provisional until it is repeatable.

### ✅ Resolved — use Amazon Nova instead. No action needed.

Nova is AWS **first-party**, so it needs no Marketplace subscription and is unaffected by the payment
issue. Verified working and emitting valid JSON on the first attempt:

| Model | in / out per M tokens | |
|---|---|---|
| `apac.amazon.nova-micro-v1:0` | ~$0.035 / $0.14 | cheapest |
| **`apac.amazon.nova-lite-v1:0`** | **~$0.06 / $0.24** | **the default** |
| `apac.amazon.nova-pro-v1:0` | ~$0.80 / $3.20 | quality comparison |

Nova Lite is ~4× cheaper than Claude Haiku and ~50× cheaper than Sonnet, so **LLM inference stops
being a meaningful part of the budget.** Also verified working and useful as evaluation comparators:
`qwen.qwen3-32b-v1:0`, `mistral.ministral-3-8b-instruct`, `google.gemma-3-12b-it`,
`openai.gpt-oss-120b-1:0`.

**Optional, only if you later want Claude specifically:** Billing and Cost Management → **Payment
preferences** → add a valid card, then re-run the scan in §7. Not required for this project.

### So the real remaining list is short

1. **MongoDB Atlas** — the old cluster is gone; this is the only hard blocker. (§1)
2. **AWS Budgets alerts** — do this before real Bedrock usage. (§2)
3. **An S3 bucket for AGENTIQ.** (§3)
4. **A dedicated IAM user for the app.** (§4)
5. **Wire it all into `.env` and verify.** (§5)

Roughly 30–40 minutes total.

---

## 1. MongoDB Atlas — from scratch  ⚠️ THE BLOCKER

Your old cluster `cluster0.t0xwwwe.mongodb.net` returns `NXDOMAIN`. Free M0 clusters are reclaimed
after prolonged inactivity, so it is gone and the credentials in `.env` are dead. Nothing can run
against real data until this is replaced.

### 1.1 Create the cluster

1. Go to **https://cloud.mongodb.com** and sign in (the account still exists even though the cluster
   does not — the same Google/email login should work).
2. **Create a new Project** — name it `AGENTIQ`. Keeping it separate from your other projects makes
   the network and user rules much easier to reason about.
3. **Create a Deployment → M0 (FREE)**. Confirm the card says **$0.00/month** before continuing.
4. **Provider: AWS. Region: Mumbai (ap-south-1).** Match the AWS region so latency stays low.
5. Name the cluster `agentiq`.

### 1.2 Database user

Atlas will prompt for a user during creation, or use **Database Access → Add New Database User**.

- Username: `agentiq_app`
- Password: **click Autogenerate Secure Password and copy it.** Do not invent one by hand, and do not
  reuse anything.
- Role: **Read and write to any database**.

> **Password gotcha that will waste your afternoon:** if the password contains `@ : / ? # [ ] %`
> it *must* be percent-encoded inside the connection string, or the URI parser will read it as a
> host separator and produce a baffling error. Autogenerated passwords usually avoid these, but
> check. `@` becomes `%40`, `#` becomes `%23`, `/` becomes `%2F`.

### 1.3 Network access

**Network Access → Add IP Address.**

- For local development: **Add Current IP Address**.
- **Important for later:** App Runner does not have a stable outbound IP. When you deploy in
  Phase 15 you will need either `0.0.0.0/0` (allow from anywhere) or an Atlas VPC peering /
  PrivateLink setup. For a student project `0.0.0.0/0` is acceptable **because the database user
  still requires a strong password** — but say so explicitly in the report rather than leaving it
  looking like an oversight. It is a deliberate trade-off, not an accident.

### 1.4 Get the connection string

**Database → Connect → Drivers → Node.js**. You get something like:

```
mongodb+srv://agentiq_app:<db_password>@agentiq.xxxxx.mongodb.net/?retryWrites=true&w=majority
```

Replace `<db_password>` with the real password, and **add the database name** before the `?`:

```
mongodb+srv://agentiq_app:REALPASSWORD@agentiq.xxxxx.mongodb.net/agentiq?retryWrites=true&w=majority
```

> Without `/agentiq` Mongoose connects to a database literally named `test`. Everything appears to
> work and your data ends up in the wrong place.

### 1.5 Verify

Put it in `server/.env` as `MONGO_URI=...`, then:

```bash
cd ~/Desktop/Projects/AGENTIQ && npm run dev:server
```

You want `MongoDB connected` in the log and:

```bash
curl -s http://localhost:3001/api/health | python3 -m json.tool
```

showing `"mongo": "connected"` and `"status": "ok"`.

---

## 2. AWS Budgets — do this BEFORE using Bedrock properly

Your ceiling is $40/month. Set the alarm before the spend, not after.

1. Console → **Billing and Cost Management → Budgets → Create budget**.
   Budgets always lives in **us-east-1**; that is normal and not a mistake.
2. **Cost budget → Monthly → Fixed → $40.**
3. Name it `agentiq-monthly`.
4. Add **three** alert thresholds — one is not enough, because the first tells you nothing about
   trajectory:
   - **60%** ($24) — actual
   - **85%** ($34) — actual
   - **100%** ($40) — **forecasted**, which warns you days before you hit it
5. Email: your address on all three.

Or by CLI:

```bash
aws budgets describe-budgets --account-id $(aws sts get-caller-identity --query Account --output text)
```

to confirm afterwards.

> **Also turn on Cost Explorer** (Billing → Cost Explorer → Enable). It takes ~24h to populate, so
> enabling it now means the data exists when you want it for the report.

---

## 3. S3 bucket

Bucket names are globally unique across all of AWS, so pick something specific.

```bash
export AWS_REGION=ap-south-1
export BUCKET=agentiq-artifacts-23ucs513

aws s3api create-bucket \
  --bucket "$BUCKET" \
  --region "$AWS_REGION" \
  --create-bucket-configuration LocationConstraint="$AWS_REGION"

# Block all public access — specs and evaluation output are never public.
aws s3api put-public-access-block --bucket "$BUCKET" \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

# Versioning: an overwritten spec should be recoverable.
aws s3api put-bucket-versioning --bucket "$BUCKET" \
  --versioning-configuration Status=Enabled

# Encryption at rest.
aws s3api put-bucket-encryption --bucket "$BUCKET" \
  --server-side-encryption-configuration \
  '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
```

**Verify:**

```bash
aws s3api get-public-access-block --bucket "$BUCKET"   # all four true
aws s3api get-bucket-versioning   --bucket "$BUCKET"   # Status: Enabled
```

---

## 4. A dedicated IAM user for AGENTIQ

Your current user is `cost-intel-user` — named for a different project. Reusing it works, but a
security project that runs everything as one over-permissioned identity is undercutting its own
thesis, and an examiner may well ask. Ten minutes now buys you a clean answer.

Console → **IAM → Users → Create user** → `agentiq-app` → **Attach policies directly → Create
policy → JSON**, and paste this (replace `YOUR-BUCKET`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "BedrockInvokeOnly",
      "Effect": "Allow",
      "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
      "Resource": [
        "arn:aws:bedrock:*::foundation-model/*",
        "arn:aws:bedrock:*:*:inference-profile/*"
      ]
    },
    {
      "Sid": "BedrockDiscovery",
      "Effect": "Allow",
      "Action": ["bedrock:ListFoundationModels", "bedrock:ListInferenceProfiles"],
      "Resource": "*"
    },
    {
      "Sid": "ArtifactBucketOnly",
      "Effect": "Allow",
      "Action": ["s3:PutObject", "s3:GetObject", "s3:DeleteObject", "s3:ListBucket"],
      "Resource": [
        "arn:aws:s3:::YOUR-BUCKET",
        "arn:aws:s3:::YOUR-BUCKET/*"
      ]
    }
  ]
}
```

Note what this policy does **not** grant: no `s3:*` on all buckets, no IAM, no EC2, no ability to
touch your other four buckets. That is the point, and it is a sentence worth having ready in the viva.

Then **Security credentials → Create access key → Command Line Interface**, and:

```bash
aws configure --profile agentiq
# paste the key id and secret, region ap-south-1, output json
```

**Verify it is correctly scoped — the second command should FAIL:**

```bash
AWS_PROFILE=agentiq aws s3 ls s3://agentiq-artifacts-23ucs513   # ✅ works
AWS_PROFILE=agentiq aws iam list-users                          # ❌ AccessDenied = correct
```

> **Never put these keys in `.env` or any file in this repository.** The AWS SDK reads
> `~/.aws/credentials` automatically. `.env.example` deliberately has no `AWS_ACCESS_KEY_ID` entry,
> and it should stay that way.

---

## 5. Wire it into `.env` and verify everything

Edit `server/.env` (gitignored — never committed):

```bash
# ── Replace this one — the old cluster is gone ────────────────────
MONGO_URI=mongodb+srv://agentiq_app:PASSWORD@agentiq.xxxxx.mongodb.net/agentiq?retryWrites=true&w=majority

# ── Add these ─────────────────────────────────────────────────────
AWS_REGION=ap-south-1
AWS_S3_BUCKET=agentiq-artifacts-23ucs513
AWS_PROFILE=agentiq
BEDROCK_MODEL_ID=apac.amazon.nova-lite-v1:0

# ── Tidy up the legacy Gemini names ───────────────────────────────
# The schema expects GEMINI_API_KEY. Rename whichever of
# NEW_GEMINI_API_KEY / GEMINI_API_KEY_2 is still valid, and delete the other.
GEMINI_API_KEY=...

# ── Delete MONGO_PASSWORD ─────────────────────────────────────────
# Nothing reads it; the password is already inside MONGO_URI.
```

### The verification run

```bash
cd ~/Desktop/Projects/AGENTIQ
npm run dev:server
```

The boot table should show `MONGO_URI set`, `AWS_REGION set`, `BEDROCK_MODEL_ID set`, and **no
`MISSING` rows**. Then:

```bash
curl -s http://localhost:3001/api/health | python3 -m json.tool
```

Expect `"mongo": "connected"` and `"status": "ok"`.

### Prove Bedrock end to end

```bash
cat > /tmp/b.json <<'EOF'
{"anthropic_version":"bedrock-2023-05-31","max_tokens":16,
 "messages":[{"role":"user","content":"Reply with the single word: ok"}]}
EOF

AWS_PROFILE=agentiq aws bedrock-runtime invoke-model \
  --region ap-south-1 \
  --model-id global.anthropic.claude-haiku-4-5-20251001-v1:0 \
  --body fileb:///tmp/b.json --cli-binary-format raw-in-base64-out \
  /tmp/out.json && python3 -m json.tool /tmp/out.json
```

> **The error you will hit if you use a bare model id:**
> `ValidationException: Invocation of model ID ... with on-demand throughput isn't supported.`
> Newer Bedrock models are only reachable through an **inference profile**, whose id carries a
> `global.` / `apac.` / `us.` prefix. List the ones you can actually use:
> ```bash
> aws bedrock list-inference-profiles --region ap-south-1 \
>   --query "inferenceProfileSummaries[?status=='ACTIVE'].inferenceProfileId" --output text
> ```

### Run the user migration (only after Atlas is live)

The old cluster is gone, so there may be nothing to migrate — but run the dry run regardless, because
it tells you truthfully either way:

```bash
npm run migrate:users            # DRY RUN — reports, writes nothing
npm run migrate:users -- --apply # only if the dry run looks right
```

---

## 6. Later — not now

These belong to Phase 15 and need nothing today:

- **ECR repository** + `Dockerfile` for the server
- **App Runner service** pulling from ECR
- **CloudFront distribution** in front of the web build bucket
- **GitHub OIDC identity provider** + deploy role, so CI never holds a long-lived AWS key
- **Secrets Manager** entry, replacing `.env` in production

---

## 7. Quick reference — is everything healthy?

```bash
aws sts get-caller-identity                                    # who am I
aws s3 ls s3://$AWS_S3_BUCKET                                  # bucket reachable
aws bedrock list-inference-profiles --region ap-south-1 \
  --query "inferenceProfileSummaries[?status=='ACTIVE'].inferenceProfileId" --output text
curl -s http://localhost:3001/api/health | python3 -m json.tool # app + mongo
npm test                                                        # 65 tests
```

## 8. Cost hygiene

- Check **Billing → Cost Explorer** weekly, not monthly. A surprise found on day 3 costs nothing.
- Bedrock is charged per token with **no free tier**. Groq stays primary for day-to-day development
  precisely so Bedrock spend is deliberate.
- S3, ECR and CloudFront at this volume are cents. **App Runner is the only charge that accrues while
  you are asleep** — pause the service between work sessions if the fixed cost matters.
- Delete the `agentiq` Atlas cluster only if you are certain. M0 is free and pausing is unnecessary.
