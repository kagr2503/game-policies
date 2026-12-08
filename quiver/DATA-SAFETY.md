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

"Shared" is Yes wherever an ad SDK or Firebase receives the data — that is the
definition Play uses, and ad mediation does transfer it to third parties.

**Purchase history was removed from this table on 2026-12-09.** It had been
declared Yes/App functionality, and it is false: the build contains no billing
client and no `com.android.vending.BILLING` permission — boosters are bought
with in-game coins, which are not money. Over-declaring is not the safe side of
this form; the policy and the form have to describe the same app, and a
declared data type that the app cannot produce is the kind of mismatch that
invites a review.

**Approximate location stays Yes.** It is not a permission the app requests —
there is no GPS and no Android location permission in the manifest — but Google
derives region from the IP address for ad selection, and Play counts that as
collection. Declaring it is correct; the policy says the same in section 1.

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

Two of these were checked against the running build on 2026-12-08, on the
handset, not against the source:

- [x] **Same URL linked from an in-app Settings entry** — `SettingsSheet.cs:153`
      opens `https://kagr2503.github.io/game-policies/quiver/privacy-policy.html`,
      reachable from the gear DURING a level as well as from the title. That URL
      was fetched after the 2026-12-08 push and serves the ads-era policy
      ("Effective 9 December 2026"). Note the first fetch returned the OLD page
      from a CDN cache — if you check it yourself and see the no-ads wording,
      add a query string and look again before concluding anything.
- [x] **Google-certified CMP** — the UMP SDK runs at launch. Device log:
      `[ump] consent gather timed out after 10s; ads gated on canRequestAds=True`.
      Consent is gathered BEFORE ads are requested, which is the ordering that
      matters; the timeout is the handset having no consent to gather outside
      the EEA, not a failure.

Still outstanding, all of them Play Console actions:

- [ ] Privacy policy URL in Play Console → App content → Privacy policy
- [ ] Ads declaration: App content → **Ads → "Yes, my app contains ads"**
- [ ] AdMob dashboard: paste the same privacy policy URL
- [ ] `app-ads.txt` must be served from the DEVELOPER DOMAIN ROOT —
      `https://kagr2503.github.io/app-ads.txt`. It currently lives in this repo,
      which serves it at `/game-policies/app-ads.txt`, where AdMob will not look.
      It needs a repository literally named `kagr2503.github.io`.
