# Money Tracking — iPhone-first personal finance tracker

A static, offline-first PWA starter designed around the iPhone 15 Plus. It is intended to be hosted on GitHub Pages and added to the iPhone Home Screen.

## Current features

- Encrypted local vault using Web Crypto AES-256-GCM and PBKDF2-SHA-256 (310,000 iterations).
- Expense and income entries with payment method, hierarchical category, description, editable date/time.
- Cash wallets and bank accounts with opening balances and primary account selection.
- Debit and credit card records, credit limits, outstanding balances, statement day and due-date estimate.
- Recurring bank and credit-card EMI plans. Due instalments are posted to the in-app ledger the next time the app is opened on or after the due date.
- Weekly default graph, monthly, yearly and custom-date views.
- Activity search and CSV export; encrypted JSON backup and restore.
- PWA shell caching for offline access to the app interface.
- Optional one-tap vault unlock using a passkey PRF extension on supported iOS/Safari versions. The passkey wraps the existing encryption key; the master passphrase remains the recovery option.
- One Face ID/passkey verification reveals all account balances, credit limits, outstanding balances and available credit for up to 2 minutes; leaving or closing the app locks the vault and hides them immediately.
- Editable expenses/income with payment method changes, soft deletion, restore, and an encrypted audit/history log.
- Transfers between cash/bank accounts, recorded as transfers rather than expenses.
- EMI payment methods: cash, UPI, debit card, credit card, direct bank transfer, and other account. UPI/direct-bank plans select a specific saved bank account; debit-card plans select the debit card and the bank account funding it; credit-card plans increase that card's outstanding.
- Encrypted sync to a Google Sheet using Google Identity Services and the Sheets API.

## Important security limits

This is a browser-only application, not a native iOS app. GitHub Pages cannot prove that a visitor is using one exact physical iPhone 15 Plus. WebAuthn/passkeys may be synced or available through a credential provider, and the local passkey prompt is only an additional local check. The actual encryption key is derived from the master passphrase, which must remain private.

The Google Sheet is protected by the Google account's file permissions. The app requests the `drive.file` OAuth scope and creates a private spreadsheet. Do not share that spreadsheet with other people. The Sheet stores an encrypted blob; it does not store readable transactions. Do not put API keys, client secrets, passwords or passphrases in this GitHub repository.

The Google OAuth client ID is public by design and is not a secret. Restrict its authorised JavaScript origins to your GitHub Pages origin. The app's first successful Google connection binds the local vault to the Google email it used. That check is a convenience safeguard, not a server-enforced identity boundary.

This version cannot fetch live bank balances or initiate bank transfers. EMI processing is ledger-only: due instalments are recorded when the app is next opened. A closed iOS web app cannot run a monthly job in the background.

## 1. Create the Google OAuth client

1. Open [Google Cloud Console](https://console.cloud.google.com/).
2. Create a project (or select an existing personal project).
3. Enable **Google Sheets API**.
4. Configure Google Auth Platform / OAuth consent screen. For personal use, keep the app in Testing and add your own Google account as a test user while setting it up.
5. Create an OAuth Client ID with application type **Web application**.
6. Under **Authorised JavaScript origins**, add your exact GitHub Pages origin, for example `https://YOUR-USERNAME.github.io`. Do not add a repository path to the origin.
7. Copy the Client ID. Do not create or paste a client secret into this app.

Google's official instructions:
- https://developers.google.com/identity/oauth2/web/guides/get-google-api-clientid
- https://developers.google.com/identity/oauth2/web/guides/use-token-model
- https://developers.google.com/workspace/sheets/api/quickstart/js

## 2. Publish on GitHub Pages

1. Create a GitHub repository. GitHub Pages on the Free plan requires a public repository; private-repository Pages is available on eligible paid plans. Even with a public repository, this app contains no API secret or financial records.
2. Upload `index.html`, `manifest.webmanifest`, `sw.js`, and `icon.svg` to the repository root.
3. In repository **Settings → Pages**, deploy from the `main` branch and `/ (root)`.
4. Open the GitHub Pages URL in Safari on your iPhone.
5. Create a unique master passphrase with at least 12 characters. Do not forget it: there is no password reset because the app does not hold a copy of your encryption key.
6. Open **Settings → Google Sheets sync**, paste the OAuth Client ID and tap **Connect Google**. Approve the requested access. The app creates a new spreadsheet named `Money Tracking — Encrypted Finance Vault` and stores the Sheet ID locally.
7. Keep that Sheet private. Save the Sheet ID separately so you can enter it on a replacement device together with the same Google account and passphrase.

## 3. Add to iPhone Home Screen

In Safari, open your GitHub Pages URL → Share → **Add to Home Screen**. Open Money Tracking from the new Home Screen icon. The first visit requires internet; the app shell is then cached for offline opening.

## 4. Add your details in this order

1. Add your cash wallet and bank accounts with their opening available balances.
2. Select your primary account.
3. Add debit and credit cards, including credit limits and statement dates.
4. Add recurring EMIs with the account/card from which each instalment should be recorded.
5. Start recording income and spending.

## 5. Sync behaviour

- All changes are encrypted locally immediately.
- While a valid Google access token is active, changes are also pushed to the Sheet.
- The Google browser access token is intentionally kept only in memory, not in localStorage. After closing/reopening the app, open Settings and tap **Sync now** to request a fresh token. The app now uses an empty OAuth prompt so Google should not ask for consent again after the first approval, provided your Google account session is still active. Google may still request sign-in verification if its session expires or a security check is needed. A static browser-only app cannot securely keep a refresh token or perform background refresh; that requires a backend authorization-code flow.
- When using the same Sheet on another device, enter the Sheet ID, connect the same Google account and use the same master passphrase. A newer remote vault is downloaded; otherwise the local vault is uploaded.
- Avoid editing the Sheet manually. It stores one encrypted record set in the `Vault` tab.

## Known limitations in this starter

- No bank/UPI account aggregation or automatic statement import.
- No actual payment initiation, automatic bank debit or card issuer integration.
- No guaranteed physical-device-only restriction; a native iOS app plus a backend with device attestation would be required for a stronger device-bound model.
- No server-side conflict resolution for simultaneous edits from multiple devices. Use one device at a time and sync before switching devices.
- Face ID vault unlock uses the WebAuthn PRF extension where available (Safari 18+ support is documented by WebKit). If PRF is unavailable, passphrase unlock remains available. iOS can use the device passcode as a user-verification fallback; this is not Face ID-only enforcement. Passkeys may sync through iCloud Keychain, so it is not a guarantee of one-physical-iPhone-only access.
- The first balance reveal in a session uses passkey user verification and reveals all account/card balances for up to 2 minutes. The app locks when it is sent to the background or navigated away from; reopening requires vault unlock again.
- Credit cards can store a preferred bill-payment bank account and route (for example, an Axis credit card paid through CRED / UPI from an SBI account). Recording a bill payment reduces the selected bank account and the card outstanding; it does not initiate a real payment. Credit card statement display is an estimated next bill date and due date based on the configured billing day and due-days interval; it is not an issuer-generated statement.
- EMI plans can be closed to stop future ledger instalments or deleted from the plan list. Deletion is recorded in the encrypted audit history; already-posted instalments remain in transaction history.

## Testing before entering real financial data

Use sample account numbers and test amounts first. Verify unlock, local persistence, adding transactions, EMI posting, backup/restore, and Google Sheet sync before importing real balances or account details.
