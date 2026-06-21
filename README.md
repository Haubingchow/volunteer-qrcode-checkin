# Volunteer QR Code Check-In

A free, no-install volunteer check-in/check-out web app for schools and community organizations.

Parents or volunteers scan one QR code to check in and scan the same code again to check out. Records are stored in Google Sheets through Google Apps Script. The project uses no paid services, external database, or account system.

## Features

- Mobile-first parent/volunteer flow
- Same QR code for check-in and check-out
- Configurable activities and organization text
- Active session detection
- Automatic hour calculation
- Admin dashboard, record editing, and soft deletion
- Student summaries and manual name merging
- Direct link from the admin page to the connected spreadsheet

## Project Files

```text
apps-script/
  Code.gs
  index.html
  javascript.html
  styles.html
  admin.html
  admin-js.html
docs/
  SETUP.md
  DATA_SCHEMA.md
local-preview/
  index.html
  admin.html
  server.js
LICENSE
README.md
```

No logo, proprietary artwork, or organization-specific name is included.

## Quick Start

1. Create a blank Google Sheet.
2. Open **Extensions > Apps Script**.
3. Add the six files from `apps-script/` with matching names.
4. Run `setupSheet` and approve permissions.
5. Customize the `Settings` sheet, especially `Organization Name` and `Admin Password`.
6. Deploy the script as a Web App that executes as you.
7. Share the `/exec` URL with volunteers or turn it into a QR code.
8. Add `?page=admin` to the same URL for the admin portal.

See [SETUP.md](docs/SETUP.md) for complete beginner-friendly instructions.

## Local Preview

The local preview uses browser storage and does not connect to Google Sheets.

```text
node local-preview/server.js
```

Then open:

- Parent page: `http://127.0.0.1:4174/`
- Admin page: `http://127.0.0.1:4174/admin.html`
- Test admin password: `changeme`

Use **Seed Demo Data** on the admin page to populate sample records.

## Security Model

The parent page requires no login. The admin page uses a simple password stored in the Settings sheet. Keep the Google Sheet sharing setting **Restricted** and share it only with trusted administrators.

This simple password model is intended for small organizations and is not a replacement for enterprise identity management.

## License

MIT. Educators and community organizations may use, modify, and share the project freely.
