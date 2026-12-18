# Seven-Minute Demo Plan

## Before the demo
- Use a stable internet connection and the production URL.
- Prepare test accounts with the correct roles.
- Use synthetic data and payment-provider test mode only.
- Confirm the feature flags and all required flows work immediately before presenting.
- Keep a backup screen recording or screenshots in case the live service is unavailable.

## 0:00–1:00 — Problem and SDG
Explain the real problem the module addresses, who experiences it, and the relevant Sustainable Development Goal. Keep this specific and avoid unsupported impact claims.

## 1:00–5:00 — Live module flow and risky rule
Show the normal user journey, then demonstrate one important rule and its test:
- Events: seat/capacity boundary and prevention of overbooking.
- Learning: course completion and verified-skill update.
- Work: matching based on verified skills.
- Marketplace: test payment and duplicate-webhook idempotency.
- Security (if presented as a separate module): anonymous report privacy and authorized case access.

Only demonstrate rules implemented and tested in the actual module. Never expose real secrets, private user data, or production payment credentials.

## 5:00–6:00 — Ecosystem connection
Explain the module's API/event integration and how it connects to the shared profile, notifications, or audit log. Show the real integration where possible.

## 6:00–7:00 — Team problem-solving story
Use this structure:
1. Situation: what problem or disagreement occurred?
2. Action: how did the team investigate and decide?
3. Result: what changed, and how was it verified?
4. Learning: what would you do differently next time?

## Questions
Be ready to explain architecture, feature flags, CI, tests, deployment settings, rollback, privacy, and what remains incomplete.
