# Money Tracking — Google Sync and Balance Visibility Fix

This update addresses two issues in the existing GitHub Pages app:

1. Google OAuth can temporarily background iOS Safari. The app now avoids locking and clearing the in-memory vault while the Google sign-in popup is active, and guards Google sync paths against a missing/locked vault or missing `settings` object. If the OAuth flow is left in the background for two minutes, the app locks for safety.
2. Balance visibility is now separate from the two-minute Face ID/passkey authorization window. First reveal asks for passkey verification; tapping any visible balance hides all balances immediately. Tapping again during the remaining two-minute authorization window reveals them without another verification. Leaving the app or closing it locks the vault and clears the authorization window.

## Install
1. Extract this ZIP.
2. Open the existing `Money-Tracking-` repository on GitHub.
3. Choose **Add file → Upload files**.
4. Upload all five files in this folder to the repository root, replacing files with the same names.
5. Commit the changes.
6. On iPhone, open the GitHub Pages address in Safari, refresh, then close and reopen the Home Screen app.

Do not delete the Google Sheet, clear Safari website data, or create a new vault. The encrypted storage key and Google Sheet data format are unchanged.

## Notes
- Google may still require a fresh access token after it expires. The update prevents the app's automatic background lock from clearing the active vault during the OAuth popup.
- Face ID availability depends on iOS Safari and passkey support. The passkey prompt may allow device passcode as a fallback.
- Never publish a Google Client Secret.


## Additional features in this update

- A gear icon is now visible in the top bar and opens Settings directly.
- Income transactions have a separate **Income source / website** selector: Shutterstock, Adobe Stock, Vecteezy, Envato, Pond5, Depositphotos, Magnific, Pixta, and Other income.
- The platform that paid you is stored separately from the account or cash wallet where the payment was received.
- The Home dashboard includes **Monthly income by website**, with a month selector, monthly total, per-platform totals, and share bars.
- Income source is shown in Activity and included in transaction CSV exports.
- Older income transactions without a source remain intact and are grouped as unclassified in the report.

The new `incomeSource` field is saved inside the existing encrypted local vault and included in the existing encrypted Google Sheets Vault sync. This update does not create new plaintext spreadsheet tabs or change the Google Sheet ID or encrypted vault format.
