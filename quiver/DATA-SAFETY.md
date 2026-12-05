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

## Age / content — DECIDED: 13+

**Target age: 13+ / general audience.** Quiver stays OUT of Play's Designed for
Families programme, so personalised ads remain enabled and eCPM holds at full
value (roughly 2-3x a families-restricted title). The policy states age 13,
consistent with this declaration.

Set in Play Console: **App content -> Target audience -> 13+**. Do not opt into
the Families programme.

Caution: Play can reclassify an app into Families on **content signals** even
when 13+ is declared. If the art reads as primarily child-appealing, ad
personalisation gets restricted and revenue drops sharply. This is therefore an
**art-direction constraint**, not just a form answer.

## Also required before launch

- [ ] Privacy policy URL in Play Console → App content → Privacy policy
- [ ] Same URL linked from an in-app Settings entry
- [ ] Google-certified CMP (Google UMP SDK is free) if shipping to EEA/UK
- [ ] Ads declaration: App content → **Ads → "Yes, my app contains ads"**
- [ ] AdMob/AppLovin dashboards: paste the same privacy policy URL
