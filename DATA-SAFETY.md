# Play Data Safety form — answers matching the privacy policy

Fill the Play Console Data Safety section with these. They are written to agree
with `docs/privacy-policy.html` by construction. **If you change one, change both** —
mismatch between the policy and this form is a common enforcement trigger, more
common than having a thin policy.

## Overview answers

| Question | Answer |
|---|---|
| Does your app collect or share any of the required user data types? | **Yes** |
| Is all of the user data encrypted in transit? | **Yes** (TLS) |
| Do you provide a way for users to request that their data is deleted? | **Yes** — email request, per policy §6 |

## Data types to declare

| Data type | Collected | Shared | Purpose | Optional? |
|---|---|---|---|---|
| Device or other IDs (Advertising ID) | Yes | **Yes** | Advertising or marketing; Analytics | Required |
| App interactions | Yes | Yes | Analytics; Advertising or marketing | Required |
| Crash logs | Yes | Yes | Crash logging / diagnostics | Required |
| Diagnostics (performance) | Yes | Yes | Diagnostics | Required |
| Approximate location | Yes | Yes | Advertising or marketing | Required |
| Purchase history | Yes | No | App functionality | Required |

"Shared" is Yes wherever an ad SDK or Firebase receives the data — that is the
definition Play uses, and ad mediation does transfer it to third parties.

## Do NOT declare (we do not collect these)

Name, email address, phone number, address, contacts, photos/videos, audio,
files/documents, calendar, SMS/call log, health/fitness, precise location,
installed apps, web browsing history, payment info (Google Play handles it).

## Age / content

- Target age group decides whether **Designed for Families** applies.
- Being in the Families programme **restricts personalised ads and drops eCPM hard.**
  For an ad-funded title, set the target age bracket to **13+** unless you
  specifically want the families audience.
- Keep `{{AGE_LIMIT}}` in the policy consistent with whatever you choose here.

## Also required before launch

- [ ] Privacy policy URL in Play Console → App content → Privacy policy
- [ ] Same URL linked from an in-app Settings entry
- [ ] Google-certified CMP (Google UMP SDK is free) if shipping to EEA/UK
- [ ] Ads declaration: App content → **Ads → "Yes, my app contains ads"**
- [ ] AdMob/AppLovin dashboards: paste the same privacy policy URL
