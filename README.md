# Academia Service Hub

A role-based student services portal built with Node.js and Express. The application supports student, staff, and admin workflows, including appointments, service requests, status tracking, and file attachments.

## Requirements

- Node.js 18+ recommended
- npm
- A Cloudinary account if you want attachment uploads to work

## Setup

1. Clone the repository and enter the project directory.
2. Install dependencies:

   ```bash
   npm ci
   ```

   The repository includes a `package-lock.json`, so `npm ci` installs the locked dependency tree for a reproducible fresh checkout.

3. Copy the provided environment template to `.env`:

   macOS/Linux:

   ```bash
   cp .env.example .env
   ```

   Windows PowerShell:

   ```powershell
   Copy-Item .env.example .env
   ```

   Replace `SESSION_SECRET` with a long, random value. If you want attachment uploads to work, also replace the placeholder Cloudinary credentials. The default `PORT=3000` can be changed if needed.

4. Start the application:

   ```bash
   npm start
   ```

5. Open `http://localhost:3000` in your browser.

## Demo accounts

The application initializes these local demo users when no data file exists:

| Role | Username | Password |
| --- | --- | --- |
| Student | `student` | `123` |
| Staff | `staff` | `123` |
| Admin | `admin` | `123` |

These credentials are intended for local/demo use only.

**Network exposure:** The default `app.listen(PORT)` configuration does not restrict the server to the loopback interface. Depending on your machine and firewall, other devices on the network may be able to reach the app and sign in with these public demo credentials. Run it only in a trusted development environment; do not expose port 3000 to the internet or forward it from your router. Opening `localhost` in your own browser does not, by itself, restrict who can connect.

## Data and uploads

Application data is stored in `data/db.json`. The server creates the data and upload directories when needed. Attachments are uploaded through Cloudinary, so valid Cloudinary credentials are required for that feature. Uploaded attachments are stored by a third-party service, and the application saves their delivery URLs rather than proxying downloads through its role checks. Do not upload confidential student records or other sensitive documents to this demo; possession of a publicly accessible delivery URL may allow access without signing in to the portal. Uploads are limited to 10 MB per file and accept PNG, JPG/JPEG, PDF, DOC, and DOCX files.

Attachment uploads occur before the server validates the request fields or writes the local database. A rejected request or failed database write can therefore leave an unreferenced file in Cloudinary. For demo maintenance, review unused assets in the Cloudinary console before deleting them; check existing request records first so that attachments still in use are preserved.

### Reset local demo data

To return the local app to its default demo users with empty requests and appointments, stop the server and remove `data/db.json`. On the next run, the application falls back to its built-in demo data, and the file is recreated the next time data is written.

This removes only local application data; it does not delete files already stored in Cloudinary. Back up `data/db.json` first if you need to preserve existing demo records.

### Recover from an unreadable data file

If `data/db.json` contains invalid JSON, cannot be read, or has missing or non-array `users`, `requests`, or `appointments` collections, requests that access stored data can fail instead of silently replacing existing records with demo data. A valid empty collection is represented by `[]`; do not replace a missing collection with an empty array unless you have confirmed that no records need to be recovered. Stop the server and **back up the file before making changes**. Check file permissions and JSON syntax, or restore a known-good backup. Only remove `data/db.json` if you intentionally want to reset local demo data as described above; doing so discards saved local records.

### Session behavior

Login sessions use the default in-memory `express-session` store. Restarting the Node.js process clears active sessions, so users must sign in again. The session cookie has a one-hour lifetime that is refreshed on activity; this does not make the in-memory store suitable for production use. Disabling an account prevents new logins but does not revoke existing sessions: protected routes currently trust the role stored in the session. Restart the demo server to clear all active sessions if immediate revocation is needed.

## Project structure

```text
.
├── data/           # Local JSON application data
├── public/         # Static assets
├── views/          # HTML views for role-based workflows
├── server.js       # Express application and routes
├── package.json    # Dependencies and npm scripts
├── package-lock.json # Locked dependency tree
└── .gitignore
```

## Deployment note

This repository is a course/demo application, not a production-ready authentication or persistence stack. It currently uses plaintext demo passwords, local JSON storage, and the default in-memory `express-session` store. Before deploying it for real users, replace those pieces with password hashing, persistent database-backed storage, a production session store, and environment-managed secrets.

## Development notes

- `npm start` runs `node server.js`.
- `npm run check` validates `server.js` syntax without starting the server or requiring Cloudinary credentials. It does not run functional tests.
- The default port is `3000` unless `PORT` is set.
- Keep `.env` and other credentials out of version control.
- `node_modules/` should not be committed; use `npm ci` for clean dependency installs from the committed lockfile.
