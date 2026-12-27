# Invite link website (openroll.link)

Room invites look like `https://openroll.link/join/brave-otter`. With the app installed, Android and iOS open the app straight into the room. Without it, the link shows `404.html`: the room code, an "Open in Open Roll" button and store links. (GitHub Pages serves `404.html` for any path it has no file for, which is how `/join/<code>` works on a static site.)

| File | What it's for |
| --- | --- |
| `404.html` | The invite page for `/join/<code>` (and `/join/?room=<code>`) |
| `index.html` | Home page at `https://openroll.link/` |
| `CNAME` | Tells GitHub Pages the site's domain |
| `.well-known/assetlinks.json` | Lets Android open links in the app |
| `.well-known/apple-app-site-association` | Lets iOS open links in the app |
| `.nojekyll` | Without it, GitHub Pages hides `.well-known/` |

## Publish (one time)

The SharedDice repo is private, and free GitHub Pages needs a public repo, so the site gets its own.

1. Buy `openroll.link` at any registrar.
2. On GitHub (mahrib), create a public repo, e.g. `openroll-site`. Copy everything in this folder into it, including `.nojekyll`, `CNAME` and `.well-known/`.
3. Fill in the Android fingerprint (below) and push.
4. In the repo: **Settings → Pages → Deploy from a branch**, branch `main`, folder `/ (root)`. Set **Custom domain** to `openroll.link`.
5. At the registrar, add these DNS records for the bare domain (`@`):
   - `A` → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `AAAA` → `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
6. Recommended: verify the domain for your account (**GitHub Settings → Pages → Add a domain**), so no one else can point a Pages site at it.
7. Once the certificate is issued (can take up to an hour), tick **Enforce HTTPS**. App Links and Universal Links only work over HTTPS.
8. Check these load:
   - `https://openroll.link/.well-known/assetlinks.json`
   - `https://openroll.link/.well-known/apple-app-site-association`
   - `https://openroll.link/join/brave-otter`

## Android: `assetlinks.json`

Two fingerprints are listed: the Play **app signing key** (`43:65:B5…`, from Play Console → Protected with Play → App signing), which covers installs from Google Play, and the **upload key** (`5C:60:16…`, `Keystore/matt.keystore`), which covers release builds installed directly. Dev APKs use the debug key, so links in those open the browser instead.

After installing, `adb shell pm get-app-links com.MattGates.SharedDiceRoller` should show `openroll.link: verified`. To force a re-check: `adb shell pm verify-app-links --re-verify com.MattGates.SharedDiceRoller`.

## iOS: `apple-app-site-association`

Filled in for team `Z73BJX266Q` and bundle `com.MattGates.SharedDiceRoller`. If the app ships under a different Apple team, change the team ID prefix. The Xcode export adds the Associated Domains entitlement (`Assets/Editor/DeepLinkIOS.cs`). Apple caches this file through its CDN, so changes can take a while to reach phones.

## App Store link

The App Store address is `https://apps.apple.com/app/id6838490509`. It is in `APP_STORE_URL` near the bottom of `404.html`, in that page's "invite link isn't complete" section, and in `index.html`.

## Changing the domain

The domain and path are in `Assets/Scripts/Networking/DeepLinks.cs` (`WebHost`, `WebPath`). Change them there, in `CNAME`, and in the `.well-known` files' paths together.
