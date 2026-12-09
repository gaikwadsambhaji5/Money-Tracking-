# Money Tracking — Settings screen fix

This update restores the missing Settings view and adds safe defaults for older encrypted vault data where `settings` or other arrays may be missing or null. It preserves the existing local vault storage key, encrypted Google Sheet format, and account / transaction data.

## Install
1. Extract this package.
2. Upload all five files in this folder to the root of the existing `Money-Tracking-` GitHub repository.
3. Replace files with matching names and commit the change.
4. Open the GitHub Pages URL in Safari and refresh.
5. If the old screen is still cached, close the Home Screen app, open the website in Safari, refresh once, then relaunch the Home Screen app.

The Settings page includes Google OAuth Client ID, Sheet ID, Connect Google, Sync now, copy Sheet ID, passkey setup, passphrase change, encrypted backup/restore, CSV export, and lock controls. Never add a Google Client Secret to the repository.
