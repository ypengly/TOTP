# SecureOTP

A private, offline-capable TOTP (Time-based One-Time Password) authenticator that
runs **entirely in your browser**. There is no backend, no API, and no server —
your secrets and codes never leave the device you're using.

Live demo of the shape of the app: add an account by scanning a QR code or typing
in a secret, and SecureOTP shows a rolling 6-digit code that refreshes every 30
seconds, just like Google Authenticator, Authy, or 1Password's authenticator.

---

## 1. What this app does

- Generates RFC 6238–compliant TOTP codes locally, using the Web Crypto API.
- Lets you add accounts by scanning a QR code (camera) or entering a secret by hand.
- Shows a live countdown ring for each account and refreshes every 30 seconds
  (or whatever period the account specifies).
- Stores accounts in this browser's `localStorage` — nothing is uploaded anywhere.
- Works fully offline after the first load, via a Service Worker.
- Installs as a Progressive Web App (PWA) on desktop and mobile.
- Supports search, edit, delete, JSON export/import, light/dark theme, and an
  optional PIN lock that encrypts your accounts on-device.

## 2. How TOTP works (short version)

TOTP (RFC 6238) is HOTP (RFC 4226) where the counter is derived from the clock:

```
counter = floor(unix_time / period)          # period is usually 30 seconds
code    = HOTP(secret, counter)
```

HOTP itself is: compute `HMAC(secret, counter)`, then use the last 4 bits of the
HMAC output to pick a 4-byte window out of it ("dynamic truncation"), and take
that number mod `10^digits`. Because both the server and your device compute the
same `counter` from the same clock and the same shared `secret`, they arrive at
the same code without ever talking to each other. See `js/totp.js` for the full,
tested implementation — it's verified against the official RFC 6238 test vectors.

## 3. Running locally

No build step, no server, no `npm install` required to run it:

```bash
cd totp-authenticator
python3 -m http.server 8080
# or: npx serve .
```

Then open `http://localhost:8080`. Camera access for QR scanning requires either
`localhost` or HTTPS — plain `http://` on a non-localhost address won't be
allowed to use the camera by the browser.

## 4. Deploying to Vercel

### Method 1 — GitHub → Vercel (recommended)

1. Create a new Git repository and push this project:
   ```bash
   git init
   git add .
   git commit -m "SecureOTP: local TOTP authenticator"
   git branch -M main
   git remote add origin https://github.com/<you>/totp-authenticator.git
   git push -u origin main
   ```
2. Go to [vercel.com/new](https://vercel.com/new) and import the repository.
3. Framework preset: **Other** (this is a static site — no build command needed,
   leave "Build Command" empty and "Output Directory" as `.`).
4. Click **Deploy**.
5. Open the generated `https://<your-project>.vercel.app` URL.

### Method 2 — Vercel CLI

```bash
npm install -g vercel   # one-time
cd totp-authenticator
vercel                  # deploy a preview
vercel --prod            # promote to production
```

No environment variables are required — this is a static site with no backend.

## 5. Adding an account

Tap **Add account**, then choose:

- **Scan QR code** — grants camera access only at this point, reads any
  `otpauth://totp/...` QR code, and adds the account automatically once a
  valid code is found.
- **Manual entry** — type in the issuer, account name, and Base32 secret key
  (the algorithm, digits, and period default to SHA-1 / 6 / 30s, matching what
  almost every service uses, but can be changed for services that need something
  different).

## 6. How QR scanning works

The camera stream is read frame-by-frame with [jsQR](https://github.com/cozmo/jsQR)
(bundled locally in `js/vendor/`), entirely in your browser. Frames are never
uploaded anywhere. Once a QR code decodes to a valid `otpauth://totp/...` URI,
the camera stops immediately and the account is added. Anything that isn't a
valid TOTP `otpauth://` link is rejected with a clear error message.

## 7. How offline mode works

`sw.js` is a Service Worker that caches the HTML, CSS, JS, and icon files on
first load. After that, the browser can serve the entire app from cache with
no network connection at all — and because TOTP generation is pure local math
(no API calls), your codes keep working offline too. Try it: load the app once,
then turn on airplane mode and reload.

## 8. Where account data is stored

Accounts live in this browser's `localStorage`, scoped to this site's origin.
That means:

- Data stays on this device and in this specific browser profile.
- Clearing site data, using a different browser, or switching to a private/
  incognito window will make your accounts inaccessible from that context.
- Nothing is synced across devices automatically — use **Export** to make a
  backup you can **Import** elsewhere.

## 9. Security limitations (please read)

This app follows good practice for a client-only tool, but it is **not** a
hardware-backed authenticator, and you should understand the trade-offs:

- **`localStorage` is not encrypted by default.** Anyone with access to this
  browser profile (or a malicious script able to run on this exact origin) can
  read your TOTP secrets via DevTools. The optional **PIN lock** (Settings →
  App lock) mitigates this by encrypting the stored accounts with AES-256-GCM,
  using a key derived from your PIN via PBKDF2 (200,000 iterations, SHA-256).
  The PIN itself is never stored — only a salt and the ciphertext. But this is
  still software-only protection: it does not match a hardware secure element
  (like the chip inside a YubiKey or a phone's secure enclave), and a
  sufficiently privileged attacker on your device could still capture the PIN
  as you type it or read secrets from memory while the vault is unlocked.
- **No hardware root of trust.** Real hardware tokens keep secrets in silicon
  that's designed to resist extraction even with physical access. A browser
  tab cannot offer that guarantee.
- **Browser and OS compromise = compromise.** Malware, malicious extensions, or
  physical device access can defeat any client-side protection this app offers.
- **Exports are plaintext-equivalent.** A JSON export contains raw secrets.
  Treat an exported backup file exactly like you would a written-down password.
- **Clock dependency.** TOTP requires your device clock to be reasonably
  accurate. If codes are consistently rejected by a service, check your
  system time and time zone settings — SecureOTP never "phones home" to sync
  time for you.

If you need FIDO2/hardware-backed security keys, those are a different
technology (WebAuthn) and a different trust model than TOTP.

## 10. Export / Import

- **Export** (Settings → Backup → Export): downloads a JSON file with all
  your accounts, after a warning that it contains live secrets.
- **Import** (Settings → Backup → Import): pick a previously exported file.
  Each entry is validated (valid Base32 secret + account name) before being
  merged into your existing accounts; anything malformed is skipped.

---

## Project structure

```text
totp-authenticator/
│
├── index.html          Markup for the whole app (single page)
├── manifest.json        PWA manifest
├── sw.js                 Service worker (offline app-shell caching)
├── vercel.json           Cache-control headers for sw.js/manifest.json
│
├── css/
│   └── style.css         Design tokens + all component styles
│
├── js/
│   ├── app.js             State, event wiring, timers, PIN lock UI flow
│   ├── totp.js             TOTP/HOTP, Base32, otpauth:// parsing (RFC 6238-tested)
│   ├── storage.js           localStorage persistence + optional encrypted vault
│   ├── qr.js                 Camera scanning (jsQR) + QR generation
│   ├── ui.js                  DOM rendering helpers (cards, dial, toasts, modals)
│   └── vendor/
│       ├── jsQR.js            Bundled QR decoder (MIT licensed)
│       └── qrcode.js           Bundled QR encoder (MIT licensed)
│
└── assets/icons/         App icons (PNG + SVG), generated locally
```

Both third-party libraries (`jsQR`, `qrcode-generator`) are vendored as plain
`<script>` files with no build step, so the whole app can be served as static
files and keeps working offline — no CDN dependency at runtime.
