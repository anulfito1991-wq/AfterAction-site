# AfterAction — Site

Public marketing + privacy + support site for the **AfterAction** iOS app.

Deployed via GitHub Pages from this repo's `main` branch root.

## Pages

| File | Purpose | Use in App Store Connect |
|---|---|---|
| `index.html` | Landing page — hero + features + disclaimer | Marketing URL (optional) |
| `privacy.html` | Privacy Policy | **Privacy Policy URL** (required) |
| `support.html` | Support / FAQ | **Support URL** (required) |

## Live URLs

- Landing: `https://anulfito1991-wq.github.io/AfterAction-site/`
- Privacy: `https://anulfito1991-wq.github.io/AfterAction-site/privacy.html`
- Support: `https://anulfito1991-wq.github.io/AfterAction-site/support.html`

## Editing

```bash
git clone https://github.com/anulfito1991-wq/AfterAction-site.git
cd AfterAction-site
# edit privacy.html / support.html / index.html as needed
git commit -am "update copy"
git push
```

GitHub Pages rebuilds within ~30 seconds of pushing to `main`.

## Brand

- Background gradient: `#0a1228` → `#121e45` → `#2a3a1d` (deep navy → service blue → olive)
- Accent gold: `#d4a03a`
- Signal red: `#c93a3a`
- Sand text: `#f4e9d2`
- Glass cards: `rgba(255, 255, 255, 0.04)` over `backdrop-filter: blur(18px)`

Design ethos: **restrained military aesthetic** — no neon, no party colors. Quiet authority.

## Related

- App: [`anulfito.AfterAction`](https://apps.apple.com/) (TBD)
- App source repo: private (Anulfo's local Desktop)
- Pattern matches: Liquid Alchemy, NeonBlocks, Neon Mahjong site repos
