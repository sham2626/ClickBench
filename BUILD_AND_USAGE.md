# Build and Usage Instructions

## Share the Source Code

Use GitHub, GitLab, Bitbucket, or a zipped source folder.

Do not include generated folders such as:

- `node_modules/`
- `dist/`
- `dist-electron/`
- `release/`

The recipient should install dependencies locally with `npm install`.

## Clone From Git

```bash
git clone <your-repository-url>
cd "ClickHouse IDE - ClickBench"
npm install
```

Replace `<your-repository-url>` with the public repository URL after you publish it.

## Run in Development

```bash
npm run dev
```

This starts the renderer build, Electron main build, and desktop app together.

## Build for Windows

Run this on Windows:

```bash
npm run dist
```

Output files:

- `release/ClickHouse IDE Setup 0.1.0.exe`
- `release/ClickHouse IDE Portable 0.1.0.exe`

Use the setup file for normal installation. Use the portable file when you want to run the app without installing it.

## Build for macOS

Run this on macOS:

```bash
npm run dist:mac
```

Output files:

- `release/ClickHouse IDE Mac 0.1.0.dmg`
- `release/ClickHouse IDE Mac Portable 0.1.0.zip`

The ZIP file is the closest macOS equivalent to a portable app. The DMG is the standard Mac distribution format.

## macOS Security Warning

The app is not Apple-notarized by default. macOS may block it the first time.

To open it:

1. Right-click the app.
2. Select `Open`.
3. Confirm the security prompt.

For public production distribution, sign and notarize the macOS build with an Apple Developer account.

## Use the App

1. Open ClickHouse IDE.
2. Enter the ClickHouse host, port, username, and password.
3. Enable TLS if your server uses HTTPS.
4. Click connect.
5. Select a default database from the database list.
6. Create or open a SQL tab.
7. Write a query.
8. Run the query with `Run Query`, `Ctrl+Enter`, or `Shift+Enter`.
9. Review results in the table.
10. Use `Fetch more` to load additional rows when available.
11. Export results using Excel, CSV, JSON, or SQL INSERT.

## Query Result Behavior

The app fetches an initial batch of rows so large result sets do not freeze the UI.

The result header shows:

- fetched rows currently loaded in the app
- total rows calculated by ClickHouse when available
- query execution time

The total count is calculated with ClickHouse using a count query around the original query. For complex queries, this count can take longer or be unavailable.

## Publish Publicly on GitHub

Install Git first if it is not already installed.

```bash
git init
git add .
git commit -m "Initial public release"
git branch -M main
git remote add origin https://github.com/<your-user-or-org>/<repo-name>.git
git push -u origin main
```

After publishing, your source code address will be:

```text
https://github.com/<your-user-or-org>/<repo-name>
```

Your clone address will be:

```text
https://github.com/<your-user-or-org>/<repo-name>.git
```
