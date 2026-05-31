# ClickHouse IDE Release Notes

## 0.1.0

Initial public release of ClickHouse IDE, a lightweight desktop SQL client for ClickHouse built with Electron and React.

### Highlights

- Connect to a ClickHouse server with host, port, username, password, and optional TLS.
- Browse databases and tables in a collapsible sidebar.
- Select the default database with a radio-style database selector.
- View connection/server status and ClickHouse server version.
- Use multiple SQL editor tabs, rename tabs, save tabs, and restore the previous workspace.
- Run queries from the button or keyboard shortcuts: `Ctrl+Enter` and `Shift+Enter`.
- Show raw ClickHouse syntax, logic, and runtime errors without rewriting the server message.
- Suggest table names while typing SQL.
- Fetch large result sets in batches so the first result view loads quickly.
- Show fetched row count and database-calculated total row count when ClickHouse can calculate it.
- Fetch additional rows on demand.
- Search, sort, and optionally paginate the currently fetched result set.
- Export result data as `Excel (.xlsx)`, `CSV`, `JSON`, or `SQL INSERT`.
- Show export progress and completion notification.
- Package Windows builds as installer and portable `.exe`.
- Include macOS build configuration for `.dmg` and portable `.zip` builds on a Mac.

### Distribution Files

Windows builds are generated in `release/`:

- `ClickHouse IDE Setup 0.1.0.exe`
- `ClickHouse IDE Portable 0.1.0.exe`

macOS builds should be generated on macOS:

- `ClickHouse IDE Mac 0.1.0.dmg`
- `ClickHouse IDE Mac Portable 0.1.0.zip`

### Known Limitations

- The first release supports one active ClickHouse connection at a time.
- Explorer scope is limited to databases and tables.
- Builds are unsigned and not notarized, so Windows SmartScreen or macOS Gatekeeper may show a warning.
- macOS artifacts should be built on a Mac. Cross-building macOS packages from Windows is not reliable.
- The total result count is calculated by ClickHouse using `SELECT count() FROM (...)`; very complex queries may make this count expensive.
