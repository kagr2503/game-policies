# Game policies

Public privacy policies for games published by Kapil Agrawal, hosted on GitHub
Pages. **One repo for all games** — each title gets its own folder, so adding a
game never touches an existing live URL.

Game *source code* lives in separate private repositories. This repo is public
only because GitHub Pages requires it on a free account, and because a privacy
policy must be reachable without login (Play Console checks this).

## Layout

```
docs/
  index.html                     -> https://kagr2503.github.io/game-policies/
  quiver/privacy-policy.html     -> .../game-policies/quiver/privacy-policy.html
<game>/DATA-SAFETY.md            Play Data Safety answers (not published)
```

Only `docs/` is served. The per-game `DATA-SAFETY.md` files are working notes
that must stay consistent with the published policy.

## Publish

1. Create a **public** repo `game-policies` (no README, no .gitignore).
2. `git push -u origin main`
3. Settings -> Pages -> Source: **main**, folder **/docs**.
4. Verify in a private window — it must load **without login**.
5. Paste the game's policy URL into Play Console, AdMob and AppLovin.

## Adding a game

1. `mkdir -p docs/<game>` and copy an existing policy as the starting point.
2. Update app name, effective date, and **the mediated ad-network list** — every
   network you enable is a data recipient that must be named.
3. Add a line to `docs/index.html`.
4. Add `<game>/DATA-SAFETY.md` and keep it consistent with the policy. A
   mismatch between the policy and the Play Data Safety form is a common
   enforcement trigger — more common than a thin policy.

## Scope

Launch-grade starting points written for a specific SDK stack (AdMob, AppLovin
MAX, Unity Ads, Firebase Analytics/Crashlytics/Remote Config). Not legal advice.
Once a game earns meaningfully, a lawyer's review is worth the few hundred
dollars, particularly on EEA consent.
