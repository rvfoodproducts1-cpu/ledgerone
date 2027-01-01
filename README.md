# LedgerOne iOS prototype v1

This is an offline-first browser prototype intended for Safari on iPad and iPhone.

## What is included
- Local IndexedDB storage on each device
- Basic chart of accounts
- One debit / one credit journal-entry capture
- PHP display formatting
- JSON branch export and import
- Duplicate-ID protection on import
- Full local backup export

## Important limitations
- This is a prototype, not production accounting software.
- The journal screen saves balanced entries as local drafts. It does not implement a validated posting engine, approval workflows, tax rules, period closing, AR/AP subledgers, or audited financial statements.
- Imported records are marked received-for-review, not posted.
- Each iOS device has a separate local database. There is no automatic cross-device sync.
- Do not store real company financial records until security, backup/restore, accounting controls and multi-device tests are completed.
- Browser storage can be cleared or evicted by iOS. Export backups regularly and keep copies on external storage.
- To install as a Home Screen PWA with reliable offline app-shell caching, serve over HTTPS and add a web manifest/service worker. This package is a local prototype and is not yet hosted.

## iPad/iPhone use
For testing, open `index.html` in a compatible browser environment. The most reliable installation route is to serve the app over HTTPS, open it in Safari, then Share > Add to Home Screen. A local file preview may restrict IndexedDB or download behavior.

## Branch transfer
1. Configure a unique branch name in Settings on each branch device.
2. Enter local test journals.
3. On the branch device, choose Branch transfer > Export branch package.
4. Send the JSON file to the main iPad using AirDrop or Files.
5. On the main iPad, import the JSON package.
6. Review imported entries before any future posting process.

The main iPad must use a distinct branch name such as Main Office. Do not import a device's own backup as a branch package.
