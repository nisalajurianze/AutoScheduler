# Troubleshooting

## Installation

### SmartScreen blocks or warns about setup

The v1.0.3 installer is unsigned.

1. Download only from the official website.
2. Verify the SHA-256 in [Installation](INSTALLATION.md#verify-the-download).
3. Continue only when the hash matches exactly.

### Setup says a file is used by another process

1. Close the main Auto Scheduler window.
2. Close Network control.
3. End `AutoScheduler.exe` in Task Manager if it remains active.
4. Run setup again.
5. Restart Windows if the destination remains locked.

### Custom install location is not the exact folder selected

Setup treats a custom selection as the parent folder and creates an `AutoScheduler` child folder. Selecting an existing folder already named AutoScheduler does not create a duplicate nested folder.

## Scheduling

### Schedule task reports an invalid date or time

- Use the calendar and clock buttons to avoid formatting mistakes.
- Use `YYYY-MM-DD` for a typed date.
- Use 24-hour `HH:mm` time.
- A one-time trigger must be in the future.

### Task does not appear under Scheduled tasks

- Select Refresh.
- Confirm the schedule preview was accepted.
- Check History for a registration failure.
- Confirm Windows Task Scheduler is available.
- Search Windows Task Scheduler for an `AutoShutdown_` task name.

### Task did not run

- Confirm the PC was powered on or in a supported wake state.
- Confirm the task is enabled.
- Check whether a run-time condition caused Skipped status.
- Review History for Failed, Cancelled, or Skipped.
- Check Windows power and wake-timer settings.
- Test with **Show message** after one minute.

### Warning appeared at the wrong time

The warning is intentionally scheduled before the final action by the configured warning minutes. For repeating schedules near midnight, warning day handling may differ from the final action day so the warning still occurs before the action.

### Cancelling warning deleted nothing

This is expected. Cancel skips only the current run. The repeating task remains scheduled.

## Power and wake

### Wake from sleep or hibernate does not work

- Enable **Wake the PC if Windows allows**.
- Allow wake timers in Windows power settings.
- Confirm the device firmware supports wake timers.
- Test while connected to AC power.
- Confirm the device entered sleep or hibernate, not full shutdown.

### Shutdown or restart waits too long

Windows can wait for applications and system services. Review graceful and force-close settings. Save open work before testing a disruptive action.

## Close software

### App is not listed

- Start the application once and reopen the picker.
- Search by executable name.
- Refresh installed application data.
- Some Store/MSIX apps do not expose a safe executable.

### Wrong process was selected

Remove or edit the scheduled task. Reopen the picker and confirm the executable path/process details before rescheduling.

### App stays open

- Increase Graceful close wait.
- Enable force close only after saving work.
- Confirm the selected executable is the process that owns the app window.
- Some apps relaunch through a background service or updater.

## Routines and conditions

### Routine partly ran and then stopped

Open History and inspect each Step entry. Version 1.0.3 reports the final plan as Failed when any step fails.

### Task is always skipped

- Confirm the selected condition.
- Check its threshold/value.
- For **App is running**, use the executable/process name.
- For battery conditions, confirm Windows reports a battery.
- Test with the condition set to Always.

## Scheduled task management

### Duplicate or edit rejects a one-time task

A copied past one-time trigger is invalid. Set a new future date and time before saving.

### Import fails

- Confirm the file is valid JSON exported by a compatible Auto Scheduler version.
- Review required app paths and command targets.
- Replace past one-time dates.
- Import from a trusted local file.

## History

### History is empty

- Select Refresh history.
- Run a one-minute Show message test.
- Confirm application data has not been removed.
- Use Open log folder to inspect the local history file location.

### Clear history removed future tasks

Clear history should not remove Windows scheduled tasks. Select Scheduled tasks and Refresh. If tasks are absent, check whether Remove or uninstall was used instead.

## Network control

See the full [Network troubleshooting section](NETWORK_CONTROL.md#troubleshooting-network-rules).

### Browser block works but another app block does not

The other app may use a helper process, service, packaged runtime, VPN, or proxy. Confirm the actual executable under Task Manager and inspect Active rules.

### Wi-Fi and Ethernet are connected, but per-app routing does not work

Windows can keep both adapters connected, but Auto Scheduler adapter lock does not create per-app routes. It restricts an app to the current default interface only. Restore the rule when the intended adapter is not the Windows default.

### Restore button is unavailable

- Refresh the workspace.
- Select the app in Active rules, not only the installed-app list.
- Use Restore all active when the original app entry is unavailable.
- Reopen Network control and approve UAC.

## Uninstall

### Install folder remains after Finish

The running uninstaller schedules a hidden cleanup process because it cannot delete itself immediately.

- Wait up to one minute.
- Close File Explorer windows displaying the folder.
- Restart Windows if a file remains locked.

### Uninstall cannot restore network rules

Approve the UAC prompt. The uninstaller requires administrator permission to remove managed firewall rules. If approval is cancelled, reopen the uninstaller and try again.

## Collect information for support

Include:

- Windows version/build.
- Auto Scheduler version.
- Exact action, target, repeat mode, and condition.
- Reproduction steps.
- History status and message.
- Relevant screenshot with personal details removed.
- For Network control, selected executable and Current rule.

Then open a [bug report](https://github.com/nisalajurianze/AutoScheduler/issues/new?template=bug_report.yml).
