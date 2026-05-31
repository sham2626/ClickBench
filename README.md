# ClickHouse IDE

ClickHouse IDE is a minimal desktop SQL client for ClickHouse. It is built with Electron, React, and TypeScript, and is designed as a lightweight alternative to larger database tools when the main workflow is connecting to ClickHouse, writing SQL, viewing results, and exporting data.

## Features

- ClickHouse connection form with TLS support.
- Collapsible database/table explorer.
- Default database selection.
- Server status and version display.
- Multi-tab SQL editor with saved queries.
- SQL table-name suggestions.
- Keyboard query execution with `Ctrl+Enter` or `Shift+Enter`.
- Raw ClickHouse error display.
- Fast first-page result loading with fetch-more support.
- Database-level total result count when ClickHouse can calculate it.
- Result search, sort, and optional pagination.
- Export to Excel, CSV, JSON, and SQL INSERT.
- Windows installer and portable executable.
- macOS build configuration for DMG and portable ZIP.

## Requirements

- Node.js 20 or newer.
- npm.
- Windows for Windows `.exe` builds.
- macOS for Mac `.dmg` and `.zip` builds.

## Development

```bash
npm install
npm run dev
```

## Build

Build the application assets:

```bash
npm run build
```

Build Windows installer and portable executable:

```bash
npm run dist
```

Build macOS DMG and portable ZIP on a Mac:

```bash
npm run dist:mac
```

Build artifacts are written to `release/`.

## Release Files

Windows:

- `release/ClickHouse IDE Setup 0.1.0.exe`
- `release/ClickHouse IDE Portable 0.1.0.exe`

macOS:

- `release/ClickHouse IDE Mac 0.1.0.dmg`
- `release/ClickHouse IDE Mac Portable 0.1.0.zip`

## Notes

This project is currently unsigned. Windows SmartScreen or macOS Gatekeeper may warn before launch. For public production distribution, use proper code signing and Apple notarization.

## Documentation

See [BUILD_AND_USAGE.md](BUILD_AND_USAGE.md) for detailed build, sharing, and usage instructions.

See [RELEASE_NOTES.md](RELEASE_NOTES.md) for release notes.
