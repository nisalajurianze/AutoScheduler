# Security and privacy

## Local-first design

Auto Scheduler registers plans through Windows Task Scheduler and stores its operational history on the local PC. The desktop application does not require a cloud account to create or run a schedule.

The public website is hosted on Vercel and provides product information and the installer download. Normal web-hosting request data is subject to the hosting platform's operation.

## Permissions

### Standard user context

The main application and default per-user setup do not require permanent administrator access.

### Administrator context

Windows UAC approval is requested when:

- Network control creates app-specific firewall rules.
- Network control removes managed firewall rules.
- Adapter lock changes interface-specific rules.
- Windows Update traffic rules are created or restored.
- Uninstall restores managed network access.

The elevated Network process ends when its window closes.

## Firewall ownership

Auto Scheduler uses managed rule-name prefixes for its app and Windows Update controls. This allows the application and uninstaller to rediscover and remove their own rules after restart.

Restore and uninstall are designed to remove Auto Scheduler-owned rules without deleting unrelated Windows Firewall rules.

## Installer verification

Version 1.0.3 is unsigned. Verify its SHA-256 before running:

```text
B37A1290154BD8746B3A7E667C7304BF90AAC368C2223D476B2A1DA3C9C8E218
```

```powershell
Get-FileHash .\AutoSchedulerSetup.exe -Algorithm SHA256
```

Download only from:

`https://auto-scheduler-cyan.vercel.app/downloads/AutoSchedulerSetup.exe`

## Sensitive targets

Actions can contain process names, messages, or commands. Treat exported schedule JSON and screenshots as potentially sensitive because they can reveal application names, file paths, or command text.

Before sharing diagnostics:

- Remove usernames from paths when possible.
- Remove private messages and command arguments.
- Do not share passwords, API tokens, cookies, or authentication files.
- Crop screenshots to the relevant Auto Scheduler area.

## Command action

Run command executes user-supplied text. Review and test a command manually before scheduling it. Do not import command schedules from an untrusted source.

## Force close

Force close can discard unsaved data. Prefer graceful close with an adequate wait period.

## Data removal

The uninstaller can remove Auto Scheduler application data when selected. It also removes Auto Scheduler tasks, shortcuts, application files, and managed firewall rules.

## Reporting a security concern

Do not publish exploitable details, credentials, or private logs in a public issue. Contact the publisher through the profiles listed in the repository README and provide a minimal non-sensitive summary first.
