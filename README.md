# CAR RACING X — Public Website (GitHub Pages source)

Static, dependency-free website intended for a public GitHub Pages repository named `<username>.github.io`.

## Files

| File | Purpose |
|---|---|
| `index.html` | Public landing page: game overview, privacy summary, support contact |
| `privacy-policy.html` | Full privacy policy (AdMob, Unity Ads mediation/bidding, Google UMP, no login/account) |
| `app-ads.txt` | IAB app-ads.txt placeholder — **replace `pub-XXXXXXXXXXXXXXXX` with the real AdMob Publisher ID before production ads / Play listing go live** |
| `styles.css` | Shared responsive styles (no external fonts or scripts) |
| `assets/play-icon-512.png` | 512×512 app icon (copy of `StoreListing/play-icon-512.png`) |
| `assets/feature-graphic-1024x500.png` | 1024×500 feature graphic (copy of `StoreListing/feature-graphic-1024x500.png`) |

## Publish checklist (after GitHub username + approval)

1. Create public repository `<username>.github.io`.
2. Upload contents of this `Website` folder to the repository root (so `index.html`, `privacy-policy.html` and `app-ads.txt` sit at the domain root).
3. Enable GitHub Pages: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`**.
4. Verify over HTTPS:
   - `https://<username>.github.io/`
   - `https://<username>.github.io/privacy-policy.html`
   - `https://<username>.github.io/app-ads.txt`
5. Use the privacy policy URL in Google Play Console (Store listing → Privacy policy) and AdMob (EU consent message / app settings).
6. Use the same website root URL as the developer website on Google Play and the Unity organization profile so the `app-ads.txt` crawler can find `https://<username>.github.io/app-ads.txt`.
7. Before production ads: replace `pub-XXXXXXXXXXXXXXXX` in `app-ads.txt` with the real AdMob Publisher ID, re-upload, and re-verify.

## Notes

- Pages contain no analytics, cookies, external fonts, or third-party scripts.
- Effective date in the privacy policy: **December 20, 2026**. Update it whenever the policy changes.
- The privacy policy states that the current release has no separate in-app Privacy Options menu. Update that paragraph if a persistent in-app privacy options entry is added to the game.
