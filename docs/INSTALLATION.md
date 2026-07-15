# Installation, updates, and uninstall

## Requirements

- Windows 10 or Windows 11, x64.
- A standard per-user installation location.
- Windows Task Scheduler available for saved plans.
- Administrator approval only for Network control firewall changes.
- No separate Python runtime is required.

## Download the installer

Download the current setup from the official site:

[`AutoSchedulerSetup.exe`](https://auto-scheduler-cyan.vercel.app/downloads/AutoSchedulerSetup.exe)

Current release metadata:

| Field | Value |
| --- | --- |
| Version | 1.0.3 |
| Publisher | Nisala Jurianze |
| Platform | Windows 10/11 x64 |
| Size | 36,172,982 bytes (34.5 MB) |
| Digital signature | Unsigned |
| SHA-256 | `B37A1290154BD8746B3A7E667C7304BF90AAC368C2223D476B2A1DA3C9C8E218` |

## Verify the download

Open PowerShell in the folder containing the installer:

```powershell
Get-FileHash .\AutoSchedulerSetup.exe -Algorithm SHA256
```

The reported hash must exactly match the value above. Do not run a file with a different hash.

## Windows SmartScreen

Version 1.0.3 is not digitally signed, so Windows may display a SmartScreen warning.

Only continue when:

1. You downloaded the installer from the official Auto Scheduler website.
2. The SHA-256 checksum matches.
3. The file name is `AutoSchedulerSetup.exe`.

After verification, Windows may offer **More info** and **Run anyway**. If the source or checksum is uncertain, cancel setup and download the file again from the official site.

## Install

1. Open `AutoSchedulerSetup.exe`.
2. Review the install location.
3. Use **Browse** to choose a parent folder when required. Setup creates an `AutoScheduler` subfolder inside a selected parent folder.
4. Choose whether to create a Desktop shortcut.
5. Choose whether to create a Start Menu shortcut.
6. Choose whether to open the app after installation.
7. Select **Install** and wait for the progress bar to reach 100%.
8. Select **Finish**.

The default installation is per-user and does not require administrator permission. Network control asks for UAC approval later, only when firewall rules must be created or removed.

## First launch

On first launch:

1. Confirm the title bar shows the Auto Scheduler icon and name.
2. Select the preferred Theme: Light, Dark, or System.
3. Create a short non-destructive test, such as **Show message** after one minute.
4. Confirm the task appears under **Scheduled tasks**.
5. Confirm its result later appears under **History**.

This verifies that Windows Task Scheduler can register and run an Auto Scheduler plan.

## Update an existing installation

1. Download and verify the new setup file.
2. Close Auto Scheduler.
3. Run the new setup and select the same install location.
4. Setup attempts to close an older running app before replacing its files.
5. Complete installation and reopen the app.

Existing Windows scheduled tasks remain registered unless they are removed by the user or the uninstaller. Review Scheduled tasks and History after an update.

If setup reports that a file is being used by another process:

1. Close Auto Scheduler and its Network control window.
2. Wait a few seconds.
3. Open Task Manager and end `AutoScheduler.exe` if it is still present.
4. Run setup again.
5. Restart Windows if another process continues to hold the destination file.

## Uninstall

Use any one of these methods:

- Windows **Settings > Apps > Installed apps > Auto Scheduler > Uninstall**.
- The Auto Scheduler uninstall shortcut in the Start Menu.
- `AutoSchedulerUninstall.exe` inside the install folder.

The uninstaller:

- Closes Auto Scheduler.
- Removes Auto Scheduler-owned app firewall rules.
- Removes Auto Scheduler-owned Windows Update firewall rules.
- Removes Auto Scheduler scheduled tasks.
- Removes Desktop and Start Menu shortcuts.
- Removes the Windows uninstall registration.
- Removes installed application files and schedules deletion of the remaining uninstall folder.

The uninstaller can also remove Auto Scheduler application data when that option is selected.

> [!NOTE]
> The final uninstall executable cannot delete itself while it is running. After Finish, a hidden cleanup process retries removal of the install folder for up to one minute.

## Clean reinstall

Use a clean reinstall only when normal repair or update steps fail:

1. Export schedules that you want to keep.
2. Uninstall Auto Scheduler.
3. Select the option to remove application data only if you want a complete reset.
4. Restart Windows.
5. Download and verify the current installer.
6. Install it again.
7. Import schedules only after the new installation opens normally.

## Related documentation

- [Complete user guide](USER_GUIDE.md)
- [Network control](NETWORK_CONTROL.md)
- [Troubleshooting](TROUBLESHOOTING.md)
- [Security and privacy](SECURITY_AND_PRIVACY.md)
