<p align="center">
  <img src="docs/assets/auto-scheduler-mark.webp" width="150" alt="Auto Scheduler AS clock and power logo">
</p>

<h1 align="center">Auto Scheduler</h1>

<p align="center">
  <strong>Schedule it once. Let Windows handle the rest.</strong><br>
  A focused Windows utility for timed power actions, app closing, routines, conditions, history, and reversible network controls.
</p>

<p align="center">
  <img alt="Version 1.0.3" src="https://img.shields.io/badge/version-1.0.3-0f766e?style=flat-square">
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat-square&logo=windows11&logoColor=white">
  <img alt="x64" src="https://img.shields.io/badge/architecture-x64-172033?style=flat-square">
  <img alt="No Python required" src="https://img.shields.io/badge/runtime-standalone-0f766e?style=flat-square">
  <img alt="Local-first" src="https://img.shields.io/badge/scheduling-local--first-172033?style=flat-square">
</p>

<p align="center">
  <a href="https://auto-scheduler-cyan.vercel.app"><strong>Product website</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://auto-scheduler-cyan.vercel.app/downloads/AutoSchedulerSetup.exe"><strong>Download for Windows</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="docs/USER_GUIDE.md"><strong>Open the user guide</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="SUPPORT.md"><strong>Get support</strong></a>
</p>

---

![Auto Scheduler Schedule workspace](docs/assets/screenshots/schedule.webp)

## What is Auto Scheduler?

Auto Scheduler turns common Windows actions into reliable scheduled plans. Choose an exact date and time or a countdown, select an action, review the summary, and save it. Windows Task Scheduler owns the registered trigger, so the Auto Scheduler window can be closed after the task is created.

This repository is the **public product documentation and media hub**. It contains guides, release information, screenshots, safety notes, and support resources. The application source code is maintained separately.

## Highlights

| Area | What you can do |
| --- | --- |
| Time | Exact calendar date, 24-hour time, countdown timer, and recent timer presets |
| Repeat | One time, daily, weekdays, weekends, or selected custom days |
| Power | Shutdown, restart, hibernate, sleep, lock, or sign out |
| Apps | Find installed software, close it gracefully, then optionally force close after a wait |
| Routines | Combine multiple actions with an independent delay for each step |
| Safety | Pre-action warning, cancel-this-run, battery checks, idle checks, power-state checks, and app-running checks |
| Management | Edit, duplicate, enable, disable, remove, import, or export scheduled plans |
| History | Review scheduled, completed, cancelled, skipped, removed, and failed events |
| Network | Block or restore app access, lock an app to the current default adapter, and control Windows Update rules |
| Experience | Light, dark, and system themes with a responsive Windows desktop interface |

## Screenshots

### Schedule and manage

| Schedule | Scheduled tasks |
| --- | --- |
| ![Schedule tab](docs/assets/screenshots/schedule.webp) | ![Scheduled tasks tab](docs/assets/screenshots/scheduled-tasks.webp) |

### Review and control

| History | Network control |
| --- | --- |
| ![History tab](docs/assets/screenshots/history.webp) | ![Network control workspace](docs/assets/screenshots/network-control.webp) |

### Familiar setup

![Auto Scheduler setup wizard](docs/assets/screenshots/setup.webp)

## Quick start

1. Download [`AutoSchedulerSetup.exe`](https://auto-scheduler-cyan.vercel.app/downloads/AutoSchedulerSetup.exe).
2. Run setup, choose the parent install folder, and select the shortcuts you want.
3. Open Auto Scheduler.
4. Select an exact Date and Time, or use Timer for an action after a duration.
5. Choose a Repeat rule and an Action.
6. Select **Schedule task**, review the summary, and confirm.

> [!IMPORTANT]
> Version 1.0.3 is not digitally signed. Windows SmartScreen may show a warning. Verify the SHA-256 checksum below before running the installer.

```text
File:    AutoSchedulerSetup.exe
Size:    36,172,982 bytes (34.5 MB)
SHA-256: B37A1290154BD8746B3A7E667C7304BF90AAC368C2223D476B2A1DA3C9C8E218
```

Verify it in PowerShell:

```powershell
Get-FileHash .\AutoSchedulerSetup.exe -Algorithm SHA256
```

Read [Installation and updates](docs/INSTALLATION.md) for SmartScreen guidance, setup options, upgrades, and uninstall steps.

## Actions

Auto Scheduler currently exposes these actions:

- Shutdown
- Restart
- Hibernate
- Sleep
- Lock
- Sign out
- Disconnect Wi-Fi
- Close software
- Show message
- Run command

The selected action can run by itself or become a step in a multi-action routine. See the [Feature reference](docs/FEATURE_REFERENCE.md) for targets, warnings, conditions, and limits.

## Safety-first scheduling

Disruptive actions deserve a review step. Auto Scheduler provides:

- A schedule preview before a task is created or updated.
- A warning countdown before the final action.
- A cancel option that skips only the current run without deleting the schedule.
- Graceful app close with a configurable wait before optional force close.
- Conditions for battery percentage, idle time, app state, AC power, and battery power.
- History records for failures, skips, cancellations, and completed routines.
- Reversible Auto Scheduler-owned Windows Firewall rules.

> [!WARNING]
> Force closing software can discard unsaved work. A fully powered-off PC cannot run a scheduled task. Wake from sleep or hibernate depends on Windows, firmware, and power settings.

## Network control, clearly explained

Network control is a separate administrator-approved workspace.

- **App rules:** checked apps have internet access. Uncheck controllable apps and apply changes to block them.
- **Active rules:** select one active app rule to restore it, or restore all Auto Scheduler-owned rules.
- **Adapter lock:** restrict one app to the connection Windows currently marks as the default route.
- **Windows Update:** block or restore Auto Scheduler-owned Windows Update traffic rules independently.

Adapter lock uses Windows Firewall interface rules. It does **not** reroute an app to a non-default connection or combine Wi-Fi and Ethernet bandwidth. Read [Network control](docs/NETWORK_CONTROL.md) before applying adapter-specific rules.

## Documentation

| Document | Purpose |
| --- | --- |
| [Installation and updates](docs/INSTALLATION.md) | Requirements, checksum verification, setup, upgrades, and clean uninstall |
| [Complete user guide](docs/USER_GUIDE.md) | Scheduling, timers, actions, warnings, conditions, routines, management, and history |
| [Feature reference](docs/FEATURE_REFERENCE.md) | Every user-facing capability, option, and expected behavior |
| [Network control](docs/NETWORK_CONTROL.md) | App access, active-rule undo, adapter lock, Windows Update, UAC, and limitations |
| [Troubleshooting](docs/TROUBLESHOOTING.md) | Common install, schedule, app, network, and uninstall problems |
| [Security and privacy](docs/SECURITY_AND_PRIVACY.md) | Local data, permissions, firewall ownership, and safe verification |
| [Release history](CHANGELOG.md) | Changes included in each documented release |
| [Support](SUPPORT.md) | What to include in a useful bug report or help request |

## System requirements

- Windows 10 or Windows 11
- x64 processor and operating system
- A standard Windows user account for installation
- Windows Task Scheduler available and enabled
- Administrator approval only when Network control creates or removes firewall rules
- Python is **not** required on the installed PC

## Current limitations

- The v1.0.3 installer is unsigned.
- A powered-off PC cannot wake itself to run a task.
- Sleep or hibernate wake depends on supported wake timers and firmware.
- Force close can discard unsaved application data.
- Adapter lock supports only the connection Windows currently identifies as default.
- Adapter lock restricts interfaces; it does not perform per-app rerouting or connection bonding.
- Some packaged or service-based apps may not expose a controllable executable.

## Release

- **Current version:** 1.0.3
- **Published:** July 14, 2026
- **Publisher:** Nisala Jurianze
- **Platform:** Windows 10/11 x64

See the [v1.0.3 changelog](CHANGELOG.md#103---2026-07-14) or the [web release page](https://auto-scheduler-cyan.vercel.app/releases).

## Support and feedback

Use [GitHub Issues](https://github.com/nisalajurianze/AutoScheduler/issues) for reproducible bugs, documentation corrections, and feature proposals. Do not post passwords, tokens, private file paths, or other sensitive information.

## Publisher

Built and published by **Nisala Jurianze**.

- [LinkedIn](https://www.linkedin.com/in/nisala-jurianze)
- [GitHub](https://github.com/nisalajurianze)
- [Product website](https://auto-scheduler-cyan.vercel.app)

---

<p align="center"><sub>Windows is a trademark of the Microsoft group of companies. Auto Scheduler is an independent utility and is not affiliated with Microsoft.</sub></p>
