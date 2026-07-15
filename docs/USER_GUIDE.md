# Complete user guide

## 1. Understand the workspace

The main window has three task areas and one separate Network workspace:

- **Schedule:** create or update a timed plan.
- **Scheduled tasks:** manage future Windows triggers.
- **History:** review what Auto Scheduler attempted and how it finished.
- **Network:** manage Auto Scheduler-owned Windows Firewall rules.

The status bar shows the current number of scheduled tasks. The Theme control switches between Light, Dark, and System appearance.

## 2. Choose when the plan should run

### Exact date and time

Use Date and Time when the action must run at a specific moment.

1. Select the Date field or calendar button.
2. Choose the required day.
3. Enter a 24-hour Time or use the clock button.
4. Confirm the Repeat mode.

Example: `2026-07-20` at `07:00` runs at 7:00 AM on July 20, 2026.

### Timer from now

Use Timer when the exact clock time is less important than the delay.

1. Enter the amount.
2. Select minutes or hours.
3. Choose **Set timer**.

Quick presets provide 30 minutes, 1 hour, and 2 hours. Recent timer values are retained as one-click choices.

### Repeat modes

| Mode | Behavior |
| --- | --- |
| One time | Runs once at the selected date and time |
| Daily | Runs every day at the selected time |
| Weekdays | Runs Monday through Friday |
| Weekends | Runs Saturday and Sunday |
| Custom days | Runs only on the selected days of the week |

For a repeating plan, the selected date establishes the first valid trigger and the selected time becomes the recurring time.

## 3. Choose an action

### Power and session actions

- **Shutdown:** closes Windows and powers off the PC.
- **Restart:** restarts Windows.
- **Hibernate:** saves the session to disk and enters hibernation when supported.
- **Sleep:** enters the configured Windows sleep state.
- **Lock:** locks the current Windows session.
- **Sign out:** signs out the current user.

### Utility actions

- **Disconnect Wi-Fi:** asks Windows to disconnect the current wireless connection.
- **Close software:** closes the selected application or process.
- **Show message:** displays the entered message when the task runs.
- **Run command:** runs the entered command through the scheduled plan.

> [!CAUTION]
> Test custom commands manually before scheduling them. Auto Scheduler cannot make an unsafe or destructive command safe.

## 4. Close software

1. Select **Close software**.
2. Open the software picker.
3. Search by application or executable name.
4. Select the correct installed application.
5. Open Advanced options when a graceful wait is needed.
6. Set **Graceful close wait (seconds)** between 0 and 300.
7. Enable **Force close apps before the action** only when necessary.

Auto Scheduler first requests a normal close. When force close is enabled, it waits for the configured grace period before ending a process that remains open.

Some desktop applications use helper processes. The picker identifies the main executable where Windows exposes it. Always confirm the selected executable before scheduling.

## 5. Add advanced safety options

Open **Advanced options** to access warnings, conditions, wake behavior, graceful close, and routines.

### Warning before action

Set a warning value in minutes for a disruptive action. Auto Scheduler creates an earlier warning trigger and a final action trigger.

At warning time, the user can cancel the current run. Cancelling one run does not delete a repeating schedule.

### Wake the PC

Enable **Wake the PC if Windows allows** to request a wake-capable task.

Wake depends on:

- Windows wake timer settings.
- Device firmware.
- Supported sleep or hibernate state.
- Power source and device policy.

A fully powered-off PC cannot execute the plan.

### Run-time conditions

| Condition | Required value | Result |
| --- | --- | --- |
| Always | None | Runs whenever triggered |
| Battery <= % | Percentage | Runs when battery is at or below the value |
| Battery >= % | Percentage | Runs when battery is at or above the value |
| Idle >= minutes | Minutes | Runs after at least that idle duration |
| App is running | Process name | Runs only while the selected process is running |
| AC plugged in | None | Runs only on external power |
| On battery | None | Runs only while using battery power |

When a condition is not satisfied, the plan is skipped and History records the reason.

## 6. Build a multi-step routine

A routine combines actions into one scheduled plan.

1. Choose the first action and its target if required.
2. Enter its delay in minutes.
3. Select **Add step to routine**.
4. Repeat for every additional step.
5. Review the routine table.
6. Choose the main Schedule task action to save the complete plan.

Example bedtime routine:

| Delay | Action | Target |
| ---: | --- | --- |
| 0 min | Show message | Saving work before shutdown |
| 2 min | Close software | Selected application |
| 5 min | Shutdown | None |

Routine delays are relative to the plan's start. Version 1.0.3 records the whole routine as Failed when any step fails.

## 7. Review and schedule

Select **Schedule task** after the trigger, repeat rule, action, target, and advanced options are ready.

The preview summarizes:

- Date and time.
- Repeat mode.
- Action and target.
- Warning behavior.
- Condition.
- Routine steps.

Confirm only after the summary matches the intended behavior. Auto Scheduler then registers the task with Windows Task Scheduler.

## 8. Manage scheduled tasks

Open **Scheduled tasks** and select a row before using a task-specific command.

| Command | Purpose |
| --- | --- |
| Refresh | Reload current Auto Scheduler tasks from Windows |
| Edit selected | Load one task back into Schedule for changes |
| Duplicate | Create a copy with the same settings |
| Enable / disable | Pause or resume the selected trigger without deleting it |
| Remove selected | Delete only the selected Auto Scheduler tasks |
| Remove all | Delete all Auto Scheduler tasks after confirmation |
| Export | Save schedule definitions as JSON |
| Import | Restore supported schedule definitions from JSON |

Double-clicking a task also opens it for editing. One-time tasks with a past trigger must be assigned a new future time before they can be updated or duplicated.

## 9. Read History

History provides a local record of task activity.

Common statuses:

- **Scheduled:** a task was created or updated.
- **Ran:** an individual action step executed.
- **Completed:** the complete plan finished successfully.
- **Cancelled:** the user cancelled the current run from its warning.
- **Skipped:** a run-time condition was not satisfied.
- **Failed:** an action or routine step returned a failure.
- **Removed:** a scheduled task was removed.

Use **Refresh history** after a task runs. **Clear history** removes history records without deleting future scheduled tasks. **Open log folder** opens the local data location for inspection.

## 10. Import and export

Export creates a JSON representation of selected Auto Scheduler plans. Use it for backup or transfer between compatible versions.

Before importing:

1. Keep a backup of the original file.
2. Import only files from a trusted source.
3. Review each imported action and target.
4. Replace past one-time dates with future dates.
5. Confirm that application paths exist on the new PC.

Importing a schedule does not install a referenced application or recreate a missing executable.

## 11. Theme and window behavior

- **System:** follows the current Windows light or dark app preference.
- **Light:** keeps the Auto Scheduler light palette.
- **Dark:** keeps the Auto Scheduler dark palette.

Main content scrolls only when the available window height cannot display it. Tables and application lists have independent scrolling so the surrounding page remains stable.

## 12. Network control

Network controls require a separate explanation because they create Windows Firewall rules. Read [Network control](NETWORK_CONTROL.md) before first use.

## 13. Remove Auto Scheduler

Use Windows Installed apps, the Start Menu uninstall shortcut, or `AutoSchedulerUninstall.exe`. Read [Installation, updates, and uninstall](INSTALLATION.md#uninstall) for the complete cleanup behavior.

## Related documentation

- [Feature reference](FEATURE_REFERENCE.md)
- [Network control](NETWORK_CONTROL.md)
- [Troubleshooting](TROUBLESHOOTING.md)
- [Security and privacy](SECURITY_AND_PRIVACY.md)
