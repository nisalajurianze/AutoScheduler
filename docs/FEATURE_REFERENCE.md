# Feature reference

This reference describes the user-facing behavior documented for Auto Scheduler 1.0.3.

## Scheduling inputs

| Feature | Values | Notes |
| --- | --- | --- |
| Date | Calendar date | Must produce a future trigger for a one-time task |
| Time | 24-hour time | Used for exact and repeating triggers |
| Timer | Numeric duration | Supports minutes and hours from the current time |
| Quick timer | 30m, 1h, 2h | Updates the date and time fields |
| Recent timer | Last used values | Provides one-click reuse of recent durations |

## Repeat rules

| Rule | Days |
| --- | --- |
| One time | Selected date only |
| Daily | Every day |
| Weekdays | Monday through Friday |
| Weekends | Saturday and Sunday |
| Custom days | Any selected combination of Monday through Sunday |

## Actions

| Action | Target required | Important behavior |
| --- | --- | --- |
| Shutdown | No | Powers off Windows after normal shutdown processing |
| Restart | No | Restarts Windows |
| Hibernate | No | Requires hibernation support and configuration |
| Sleep | No | Uses the configured Windows sleep behavior |
| Lock | No | Locks the current interactive session |
| Sign out | No | Signs out the current user |
| Disconnect Wi-Fi | No | Uses Windows wireless disconnect behavior |
| Close software | Yes | Uses an application/process executable |
| Show message | Yes | Displays the entered message |
| Run command | Yes | Executes the entered command in the scheduled plan |

## Advanced options

| Option | Range or value | Purpose |
| --- | --- | --- |
| Force close apps before action | On/off | Ends selected apps that remain open; can lose unsaved work |
| Wake the PC if Windows allows | On/off | Requests WakeToRun from Windows Task Scheduler |
| Warning before action | Minutes | Creates an earlier warning and cancel opportunity |
| Graceful close wait | 0-300 seconds | Wait between normal close request and optional force close |
| Run only when | Condition | Skips the plan when the condition is not satisfied |

## Conditions

| Condition | Value | Evaluation |
| --- | --- | --- |
| Always | None | No additional state check |
| Battery <= % | 0-100 | Current battery must be at or below the threshold |
| Battery >= % | 0-100 | Current battery must be at or above the threshold |
| Idle >= minutes | Non-negative minutes | Windows idle duration must meet the threshold |
| App is running | Process/executable | The target process must be detected |
| AC plugged in | None | External power must be connected |
| On battery | None | The device must be running on battery |

## Routine model

- A routine contains one or more action steps.
- Each step has its own delay in minutes.
- An action target is stored when the selected action requires one.
- The plan-level trigger starts the routine.
- A failed step makes the final routine status Failed in version 1.0.3.
- History includes individual step results and the final plan result.

## Scheduled task controls

| Control | Selection | Result |
| --- | --- | --- |
| Refresh | None | Reloads Auto Scheduler tasks from Windows Task Scheduler |
| Edit selected | One | Opens the stored plan in the Schedule tab |
| Duplicate | One | Creates a new plan based on the selected definition |
| Enable / disable | One or more | Pauses or resumes triggers without deleting definitions |
| Remove selected | One or more | Deletes selected Auto Scheduler tasks |
| Remove all | None | Deletes all Auto Scheduler tasks after confirmation |
| Export | Supported selection | Saves schedule data as JSON |
| Import | JSON file | Creates supported plans after validation |

## History controls

- Refresh history.
- Clear history without deleting scheduled tasks.
- Open the local log folder.
- View time, status, message, task name, and step details.

## Installed application picker

- Searches installed desktop and packaged applications.
- Shows the application name, executable/process, source, and available details.
- Keeps entries visible when Windows reports an application but no safe executable is available.
- Avoids selecting setup and uninstall executables as controllable targets.
- Can include nearby helper executables for desktop applications that use multiple processes.

## Network controls

| Workspace | Capability | Undo |
| --- | --- | --- |
| App rules | Block selected controllable applications | Re-check/apply or restore its active rule |
| Active rules | Inspect Auto Scheduler-owned rules after reopening | Restore selected active or restore all active |
| Adapter lock | Restrict one app to the current default adapter | Restore the selected app |
| Windows Update | Block Windows Update-related traffic rules | Restore Windows Update |

All network changes require UAC and use Windows Firewall. See [Network control](NETWORK_CONTROL.md).

## Installer and uninstall

- Per-user default installation.
- Custom parent folder with an `AutoScheduler` child folder.
- Optional Desktop and Start Menu shortcuts.
- Optional open-after-install behavior.
- 0-100% setup and uninstall progress.
- Registered Windows uninstall entry.
- Uninstall cleanup for app rules, Windows Update rules, scheduled tasks, shortcuts, and installed files.

## Appearance and accessibility

- Light, Dark, and System theme choices.
- Keyboard-accessible standard Windows controls.
- Scrollable content at reduced window heights.
- Independent table/list scrolling.
- Responsive layout from the default window size through maximized mode.

## Boundaries

Auto Scheduler does not:

- Run tasks while the PC is fully powered off.
- Guarantee wake support on unsupported firmware or Windows configurations.
- Preserve unsaved work when a process is force-closed.
- Reroute one application to an arbitrary non-default adapter.
- Combine Wi-Fi and Ethernet bandwidth.
- Control an application when Windows exposes no safe executable target.
