# Deployment Record

> Complete this document with what the team actually did. Do not leave example values as if they were real. Never include secret values, tokens, passwords, or database credentials.

## 1. Deployment overview

| Item | Actual value |
|---|---|
| Git repository | TODO |
| Production branch | `main` (confirm) |
| API host | Render |
| API URL | TODO |
| Web host | Vercel |
| Web URL | TODO |
| Database provider/name | TODO (do not paste credentials) |
| Deployment date | TODO |
| Team / release owner | TODO |

## 2. CI and branch protection

- [ ] Added `.github/workflows/ci.yml` in a pull request.
- [ ] Confirmed dependency installation passes.
- [ ] Confirmed build passes.
- [ ] Confirmed automated tests pass.
- [ ] Confirmed CI runs for pull requests targeting `main`.
- [ ] Enabled branch protection / ruleset for `main`.
- [ ] Required pull requests before merging.
- [ ] Required the CI status check before merging.
- [ ] Restricted force pushes and branch deletion where appropriate.

**Actual CI checks and any changes needed for this repository:** TODO

## 3. Render API deployment

- [ ] Created a Render Web Service connected to the cohort repository.
- [ ] Selected the correct root directory and runtime.
- [ ] Entered the verified build and start commands.
- [ ] Added production environment variables in Render's dashboard.
- [ ] Generated new production JWT secrets; did not reuse development secrets.
- [ ] Configured the production database connection.
- [ ] Set `ENABLED_MODULES` to an empty value for the first deployment.
- [ ] Set `WEB_URL` to the Vercel production origin.
- [ ] Deployed and checked `https://YOUR-API.onrender.com/api/health`.
- [ ] Confirmed the health response reports `{"status":"ok"}`.

**Render service name:** TODO  
**Build command:** TODO  
**Start command:** TODO  
**Health-check result and date:** TODO

## 4. Vercel web deployment

- [ ] Imported the same cohort repository into Vercel.
- [ ] Selected the correct web-app root directory.
- [ ] Entered verified install/build settings.
- [ ] Added `VITE_ENABLED_MODULES` as empty for the initial release.
- [ ] Added the `/api/*` rewrite to the actual Render API origin.
- [ ] Deployed and opened the production site.
- [ ] Registered a test account and signed in successfully.
- [ ] Verified browser requests reach the deployed API through the rewrite.

**Vercel project:** TODO  
**Root directory:** TODO  
**Build command:** TODO  
**Production URL:** TODO  
**Registration/sign-in evidence:** TODO

## 5. Feature-flag release log

Use the exact IDs expected by the application. Do not assume display names are valid flag IDs.

| Release order | Module / capability | Exact API flag ID | Exact web flag ID | API enabled | Web redeployed | Live flow passed | Evidence / issue |
|---|---|---|---|---|---|---|---|
| 1 | Events | TODO | TODO | [ ] | [ ] | [ ] | TODO |
| 2 | Learning | TODO | TODO | [ ] | [ ] | [ ] | TODO |
| 3 | Work | TODO | TODO | [ ] | [ ] | [ ] | TODO |
| 4 | Marketplace | TODO | TODO | [ ] | [ ] | [ ] | TODO |
| 5 | Security (confirm module vs core) | TODO | TODO | [ ] | [ ] | [ ] | TODO |

For every release, enable the API flag first, verify the API, then enable the matching web flag and redeploy. If the flow fails, disable the flag and fix the issue through a pull request.

### Marketplace test payment
- [ ] Configured the payment provider's test webhook URL to the deployed API endpoint.
- [ ] Verified the webhook signature using the server-side secret.
- [ ] Used only provider-issued test payment details.
- [ ] Tested duplicate webhook delivery and confirmed the operation is idempotent.
- [ ] Confirmed the seller notification is generated once.
- [ ] Confirmed no live payment credentials or real payment were used.

**Webhook endpoint (URL only):** TODO  
**Test transaction reference (non-secret):** TODO

## 6. Live ecosystem journey evidence

| # | Live action | Expected proof | Pass / fail | Screenshot / notes |
|---|---|---|---|---|
| 1 | New user signs up, joins a community, adds skills | Core profile and membership | TODO | TODO |
| 2 | User RSVPs to a community event | Events and core notification | TODO | TODO |
| 3 | User completes a course | Verified skill appears on profile | TODO | TODO |
| 4 | Gig poster views matching candidates | Verified skills affect matching | TODO | TODO |
| 5 | Buyer uses test payment | Seller receives notification | TODO | TODO |
| 6 | Anonymous report submitted and status checked with case code in private session | Reporter identity is not exposed | TODO | TODO |
| 7 | Officer views case; admin sees audit entry | Role permissions and audit trail | TODO | TODO |

Use test accounts and synthetic data. Do not put real people's sensitive information into demo reports.

## 7. Problems and fixes

| Date | Problem / error | Root cause | Fix / pull request | Verification |
|---|---|---|---|---|
| TODO | TODO | TODO | TODO | TODO |

## 8. Rollback and operational notes

- Disable the affected feature flag if a module causes a production failure.
- Revert the release through a reviewed pull request when required.
- Keep secrets in the hosting provider's environment-variable settings.
- Record deployment IDs, timestamps, test outcomes, and non-sensitive evidence.
- Confirm database backups and access permissions with the team.

## 9. Final release sign-off

- [ ] CI is passing.
- [ ] Branch protection is active.
- [ ] API health check is passing.
- [ ] Web registration and sign-in are passing.
- [ ] Each enabled module has passed its live flow.
- [ ] Ecosystem journey has been completed end-to-end.
- [ ] Documentation and screenshots are committed.
- [ ] Team has rehearsed the demo.

**Signed off by:** TODO  
**Date:** TODO
