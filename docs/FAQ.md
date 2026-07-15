# Frequently asked questions

## Does Auto Scheduler need to stay open?

No. Windows Task Scheduler owns a saved trigger after registration. The Auto Scheduler window can be closed.

## Do I need Python installed?

No. The Windows installer contains the standalone application and its required runtime.

## Can it shut down the PC at an exact time?

Yes. Select the calendar date, enter a 24-hour time, choose Shutdown, and schedule the task.

## Can I schedule an action after a duration?

Yes. Use Timer with minutes or hours, or select a 30m, 1h, or 2h preset.

## Can I cancel one shutdown without deleting the schedule?

Yes. Configure a warning before the action and cancel the current run from the warning window. A repeating schedule remains registered.

## Can Auto Scheduler wake a powered-off PC?

No. Wake-to-run can work only from compatible sleep or hibernate states when Windows, firmware, and power settings allow it.

## Can it close a selected application?

Yes. Use Close software and select the installed application. Prefer graceful close and enable force close only after saving work.

## Can I combine several actions?

Yes. Add actions to a multi-step routine and set a delay for each step.

## What happens when a condition is not satisfied?

The current run is skipped. The schedule remains registered, and History records the skip reason.

## Can I pause a schedule without deleting it?

Yes. Select it under Scheduled tasks and use Enable / disable.

## Can schedules be backed up?

Yes. Export compatible plans as JSON and import them later. Review all imported paths and commands before saving.

## How do App rules checkboxes work?

Checked means internet access is allowed. Uncheck controllable apps and apply changes to block them. Restore the app later from Active rules or by checking it and applying again.

## Can Auto Scheduler route Chrome through Wi-Fi and Telegram through Ethernet?

Not when that requires a non-default per-app route. Adapter lock can restrict one app to the connection Windows currently marks as default; it does not create per-app routes or combine connections.

## Why is an installed app unavailable in Network control?

Windows may provide its display name without a safe executable. Store apps, service-based software, launchers, and helper-process applications can require special handling.

## Can Windows Update be restored?

Yes. Use Restore Windows Update in the Network workspace. Uninstall also removes Auto Scheduler-owned Windows Update rules.

## Why does Network control ask for administrator permission?

Windows Firewall rule creation and removal require UAC approval. The elevated Network process ends when its window closes.

## Is the installer digitally signed?

Version 1.0.3 is unsigned. Verify the published SHA-256 before running it.

## How do I uninstall Auto Scheduler?

Use Windows Installed apps, the Start Menu uninstall shortcut, or `AutoSchedulerUninstall.exe` in the install folder.
