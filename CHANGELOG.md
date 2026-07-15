# Changelog

All documented Auto Scheduler release changes are listed here.

## 1.0.3 - 2026-07-14

### Added

- Dedicated Network control workspace with administrator approval scoped to that window session.
- Installed-app access controls with search, checkbox selection, bulk changes, and active-rule undo.
- Adapter lock for restricting one selected app to the current Windows default connection.
- Separate Windows Update traffic block and restore controls.
- Edit, duplicate, enable, disable, import, and export controls for scheduled tasks.
- Warning countdown and cancel-this-run behavior.
- Run-time conditions for battery, idle time, app state, AC power, and battery power.
- Multi-step routines with per-step delay and failure-aware final status.
- Light, dark, and system theme modes.

### Improved

- Faster startup and smoother Network control loading through cached background app discovery.
- Installed application discovery, including packaged Windows apps when a safe executable is available.
- Safer executable detection that avoids setup and uninstall targets.
- Graceful close workflow with optional wait before force close.
- Clearer scheduled-task and history tables.
- Compact setup and uninstall experience with the Auto Scheduler icon.
- Upgrade handling when an older application process keeps a destination file locked.

### Fixed

- Routine history now reports Failed when any step fails.
- Uninstall removes Auto Scheduler-owned app and Windows Update firewall rules.
- Network active rules remain visible after the application is reopened and can be restored individually.
- Installer folder selection creates an `AutoScheduler` subfolder when a parent folder is chosen.

### Security and release notes

- Network changes require Windows UAC approval.
- Firewall rules use Auto Scheduler-owned names so they can be discovered and removed later.
- The installer is currently unsigned. Verify the published SHA-256 before use.
