# Sticky Buttons — Legal & Support

Public pages for the **Sticky Buttons** iOS app.

| Page        | File           | URL |
| ----------- | -------------- | --- |
| Support     | `index.html`   | https://viktor-ostlund.github.io/sticky-buttons-legal/ |
| Privacy     | `privacy.html` | https://viktor-ostlund.github.io/sticky-buttons-legal/privacy.html |
| App-ads.txt | `app-ads.txt`  | see note below |

Contact: [viktortheperson@gmail.com](mailto:viktortheperson@gmail.com)

## AdMob `app-ads.txt` (important)

AdMob crawls **`https://viktor-ostlund.github.io/app-ads.txt`** (domain root), not the project path.

This repo’s `app-ads.txt` is the source of truth for the snippet, but you must also publish the same file at the GitHub Pages **user site** root:

1. Create a public repo named `viktor-ostlund.github.io`
2. Put `app-ads.txt` in that repo’s root (same contents as here)
3. Enable GitHub Pages on `main` / root
4. Confirm https://viktor-ostlund.github.io/app-ads.txt shows the one-line Google snippet
5. In AdMob → Apps → app-ads.txt → **Check for updates**

App Store **Marketing URL** can stay  
`https://viktor-ostlund.github.io/sticky-buttons-legal/` — AdMob strips the path and checks the hostname root.
