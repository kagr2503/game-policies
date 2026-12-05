# Quiver — public pages

Public-facing pages for **Quiver** (arrow puzzle game), hosted on GitHub Pages. Free, HTTPS by default, version
controlled — and unlike a generator's hosted link, it cannot expire or be gated.

## Why not S3

The S3 static-website endpoint is **HTTP-only**. Play Console and the ad
networks want HTTPS, so S3 needs CloudFront in front of it: more moving parts
and a small ongoing cost for no benefit at this scale.

## Fill these placeholders first

| Placeholder | Meaning |
|---|---|
| `Quiver` | Final or working app name |
| `Kapil Agrawal` | Publisher — your name, or a registered company |
| `kapil25agrawal@gmail.com` | Address for privacy requests (must be monitored) |
| `5 December 2026` | e.g. 5 December 2026 |
| `13` | Usually 13; must match the Play target age bracket |
| `Google AdMob, Unity Ads, Meta Audience Network, AppLovin, Mintegral, Liftoff (Vungle) and ironSource` | **Every** AppLovin MAX adapter you actually enable |

Replace across all files:

```bash
grep -rl '{{' . --include='*.html' --include='*.md' | xargs sed -i 's/Quiver/Your Game/g'
```

`Google AdMob, Unity Ads, Meta Audience Network, AppLovin, Mintegral, Liftoff (Vungle) and ironSource` is the one most often got wrong. Mediation pulls in a
dozen networks and **each is a data recipient that must be named.** List only
the adapters you switch on, and update this page whenever you add one.

## Publish

1. Create a **public** GitHub repo and push this directory.
2. Settings → Pages → Source: **main**, folder: **/docs**.
3. URL becomes `https://<username>.github.io/<repo>/privacy-policy.html`.
4. Verify it loads in a private window — it must work **without login**.
5. Paste that URL into Play Console, AdMob, and AppLovin.

## Files

- `docs/privacy-policy.html` — the policy
- `DATA-SAFETY.md` — matching Play Data Safety answers and the launch checklist

## Scope

This is a solid launch-grade starting point written for this specific SDK stack
(AdMob, AppLovin MAX, Unity Ads, Firebase Analytics/Crashlytics/Remote Config).
It is not legal advice. Once the app earns meaningfully, a lawyer's review is
worth the few hundred dollars — particularly on EEA consent.
