# The Hallucination Sniffer

> A GitHub App that blocks pull requests introducing **hallucinated package dependencies** — package names that don't exist in any official registry — before they can be merged.

Built by **Synapse Security**.

---

## The problem it solves

When developers use LLMs to write code, the model sometimes invents a dependency that *sounds* real but doesn't exist (e.g. `fastapi-async-router`). Attackers increasingly register these commonly-hallucinated names with malicious code — a supply-chain attack known as **"slopsquatting."** The moment a developer trusts the hallucination and runs `pip install`, the attack lands.

The Hallucination Sniffer catches these names at the pull-request stage, before any merge.

---

## How it works

1. **Trigger** — A pull request is opened on a connected repository.
2. **Interception** — The app receives the `pull_request` webhook and pulls out *only* the dependency files (`requirements.txt`, `package.json`). All other code is ignored.
3. **Void Detection** — Each package name is checked against the official registries (PyPI for Python, npm for JavaScript) with a fast, deterministic lookup. A `404 Not Found` means the package does not exist — "The Void."
4. **Verdict** — Findings are reported back to the PR as a failing **Check Run** plus a comment containing the `[ SYNAPSE SECURITY VETO ]`.
5. **Enforcement** — A branch protection rule / ruleset requires the check to pass, so the **Merge button is physically blocked** until the hallucinated dependency is removed.

---

## Architecture

The system is deliberately split into two parts:

| File | Role |
|------|------|
| `void_detection.py` | The deterministic core. Parses dependency files and checks each package against PyPI / npm. No third-party dependencies, no AI — just registry lookups. |
| `main.py` | The GitHub App ("the Body"). Receives webhooks, fetches PR files, runs the core, and reports the verdict back to GitHub. Built on Flask, served with gunicorn. |

### The three-verdict design (the safety guarantee)

Every package resolves to one of three verdicts:

- **`exists`** — confirmed in the registry → safe.
- **`void`** — registry returned `404 Not Found` → hallucination → **blocks the merge.**
- **`unknown`** — network error, timeout, or rate limit → **warns, but never blocks.**

This is intentional: the app **only blocks on a confirmed 404.** A flaky registry or a momentary network blip can never falsely brand a real package as a hallucination. This "fail-closed-only-on-a-real-404" rule is what keeps false positives near zero and makes the gatekeeper trustworthy.

---

## Setup

### 1. Deploy the service

Deploy `main.py` and `void_detection.py` to any always-on host. Install the dependencies:

```
flask
requests
PyJWT
cryptography
```

Production start command:

```
gunicorn main:app
```

The health endpoint (`GET /`) returns a liveness message. The webhook endpoint is `POST /webhook`.

### 2. Configure secrets

Set these as environment variables (never in code):

| Variable | Value |
|----------|-------|
| `GITHUB_APP_ID` | The App ID from your GitHub App settings |
| `GITHUB_PRIVATE_KEY` | The full contents of the `.pem` private key, including the `BEGIN`/`END` lines |
| `GITHUB_WEBHOOK_SECRET` | The webhook secret you set on the GitHub App (must match exactly) |

### 3. Create the GitHub App

- **Webhook URL:** `https://<your-host>/webhook`
- **Webhook secret:** matches `GITHUB_WEBHOOK_SECRET`
- **Repository permissions:**
  - Pull requests: Read & write
  - Checks: Read & write
  - Contents: Read-only
  - Metadata: Read (mandatory)
- **Subscribe to events:** Pull request

Install the app on the repositories you want guarded.

### 4. Enforce the check

In each guarded repository, add a branch protection rule (or ruleset) on the default branch:

- **Require status checks to pass before merging**
- Add **`Synapse Security · Void Detection`** as a required check

> Note: GitHub enforces rulesets on private repositories only on paid plans (GitHub Team / Enterprise). On public repositories, enforcement is free.

---

## Security model

The webhook is public (GitHub must reach it), but every request is verified against the webhook secret using an HMAC-SHA256 signature. Requests without a valid signature are rejected with `401`. Only GitHub — which knows the secret — gets through.

---

## Roadmap

This is a working MVP of the core mechanism. Planned next steps:

- **Cognitive layer (AI brain):** classify each void as an obvious typo vs. a likely supply-chain threat, and generate the veto wording, via an LLM API. Today the verdict text is templated.
- **npm coverage:** the `package.json` path is implemented but not yet end-to-end tested.
- **Production hardening:** move webhook processing to a background queue (GitHub expects a response within ~10s), handle monorepos / nested dependency files, add retries and structured logging.
- **Registry resilience:** caching and rate-limit handling for high-volume repositories.

---

*The Hallucination Sniffer is part of the broader Synapse platform for enterprise AI governance.*
