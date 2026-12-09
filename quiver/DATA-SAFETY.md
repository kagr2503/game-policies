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

Console state re-read on 2026-12-09, item by item, in the consoles
themselves. Three of these were already done and had been sitting here marked
outstanding; one is real and one turned out never to have been a real task.

- [x] **Privacy policy URL in Play Console** — done **6 Dec 2026**. App content →
      Actioned → *Privacy policy*, expanded to show
      `https://kagr2503.github.io/game-policies/quiver/privacy-policy.html`,
      byte-identical to the URL this repo serves.
- [x] **Ads declaration** — done **9 Dec 2026**, together with *Data safety* and
      *Advertising ID*, all three last-edited the same day. App content shows
      **11 actioned declarations and an EMPTY "Need attention" tab**, which is the
      check worth repeating: it is one read that covers every declaration at once,
      rather than opening eleven of them.
- [n/a] **AdMob dashboard privacy policy URL** — *there is no such field.* AdMob →
      Apps → Arrow Escape → App settings offers only App name, App ID, App store
      details, App verification, Approval status, Linked services, frequency
      capping and high-engagement ads. The privacy-policy requirement is met by
      the Play listing and by the consent message, not by anything pasted into
      AdMob. This line was asking for work that cannot be done.
- [ ] **`app-ads.txt` is served from NO url at all** — worse than this file used to
      claim. Measured, all three 404:
      `kagr2503.github.io/app-ads.txt`,
      `kagr2503.github.io/game-policies/app-ads.txt`,
      `kagr2503.github.io/game-policies/docs/app-ads.txt`.
      The file sits at this repo's ROOT and Pages serves only `/docs`, so it is not
      at the wrong address — it is at none. AdMob reads
      `https://kagr2503.github.io/app-ads.txt`, which needs a repository literally
      named `kagr2503.github.io`. Copying it into `docs/` does NOT fix this; the
      path would still be under `/game-policies/`.

Found while checking the above, and not previously recorded anywhere:

- [ ] **AdMob has the app TWICE, and ad serving is limited because of it.**
      Apps list: *Arrow Escape*, App ID `ca-app-pub-5163793493972176~2442183005`,
      **Approval status "Requires review"**, status detail **"Limited ad serving —
      Add store to lift limit"**, Stores **"Add store"**, package name **"—"**, and
      **0 requests in the last 7 days**. Meanwhile Apps → **"Apps to confirm (1)"**
      lists *Arrow Escape*, package **`com.kagr.quiver`**, status **"Setup
      incomplete"**, **8 ad requests in the last 7 days**, offering *Finish setup*
      / *Not my app*.
      The registered app entry was never given a package name or store link, so the
      handset's real requests cannot be matched to it and land on an unconfirmed
      second entry instead. The 0-vs-8 split across the two entries is the proof,
      and it is why the listed app is capped.

      **Attempted on 2026-12-09; BLOCKED, and the blocker is structural.** The fix
      path is real and short — Apps → Apps to confirm → *Finish setup* → under
      "Choose setup option" pick the SECOND radio, **"Add com.kagr.quiver to an
      existing AdMob app"**, then select *Arrow Escape* `…~2442183005` from the
      one-row picker. But the wizard's **Continue stays disabled until an app store
      is selected**, and no true store can be given:
      - *Link to Google Play* searched for `com.kagr.quiver` and returned nothing.
        That is not a broken search: the same box searched for "Arrow Escape" and
        returned a full page of same-named games from Pudugame, Tiker Games and
        others. **The search works; our app simply is not in Play's public index,
        because a closed-testing app has no public listing.** Do not "Add" any of
        those rows — they are other developers' apps.
      - The other checkboxes (Amazon, OPPO, Samsung, VIVO, Xiaomi) would each be a
        false statement. Ticking one DOES enable Continue — that is how the
        required-field was identified — but it was unticked and nothing submitted.

      **So this unblocks the moment the app has a public listing (open testing or
      production), and at that point it is a four-click job that MUST be done** —
      it is the difference between limited and full ad serving on the entry whose
      App ID the shipped binary actually carries.

      Beware the default: *Finish setup*'s first radio is **"Set up com.kagr.quiver
      as a NEW AdMob app"**, pre-selected, and its URL is literally `/apps/create`.
      Taking it would mint a THIRD entry with a new App ID that no shipped build
      references.

      Not urgent while in closed testing — the capped entry has earned $0.01 across
      8 requests — but it belongs on the launch checklist, not the backlog.
