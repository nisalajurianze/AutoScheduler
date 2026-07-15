# Network control

## What Network control does

Auto Scheduler uses clearly named Windows Firewall rules to control selected application traffic. The main Windows connection remains unchanged unless the user separately changes it in Windows.

Network control has three workspaces:

1. **App rules** for app-specific block and restore.
2. **Adapter lock** for restricting one app to the current default connection.
3. **Windows Update** for separate Windows Update traffic rules.

## Administrator session

Opening Network starts a dedicated elevated Auto Scheduler process. Windows displays a UAC prompt because firewall rule creation and removal require administrator permission.

Administrator access is active only for the Network control process. Closing that window ends the elevated session. The main scheduling window does not need permanent administrator access.

## App rules

### Checkbox meaning

- **Checked:** the application has normal internet access from Auto Scheduler's perspective.
- **Unchecked:** selecting Apply changes creates or keeps an Auto Scheduler block rule for that application.

This meaning is intentionally access-first: checked means allowed.

### Block an application

1. Open **Network** and approve UAC.
2. Stay in **App rules**.
3. Search for the installed application.
4. Uncheck the application.
5. Review the selection.
6. Choose **Apply changes**.
7. Confirm the result in Current rule and Active rules.

### Restore an application

Use either method:

- Check the application again and apply changes.
- Select its row under Active rules and choose **Restore selected active**.

Use **Restore all active** only when every Auto Scheduler-owned app rule should be removed.

### After reopening Auto Scheduler

Auto Scheduler scans its own firewall rule prefix. Active rules remain discoverable after the app is closed and reopened, so a rule can be restored later without remembering the original selection.

## Application discovery

The list can include:

- Installed desktop applications.
- Packaged/MSIX applications when Windows exposes a launchable executable.
- Main application executables inferred from install metadata.
- Relevant helper executables near the selected desktop application's install directory.

An application can remain visible but unavailable when Windows provides a display name without a safe executable. Auto Scheduler avoids setup and uninstall executables because blocking an uninstaller does not reliably control the application itself.

## Helper processes

Browsers, launchers, games, and desktop clients can use more than one executable. Auto Scheduler may group nearby helper executables under one managed rule set.

Restore removes the complete Auto Scheduler-owned group for the selected application. It does not remove rules created by unrelated software.

## Adapter lock

### Supported behavior

Adapter lock restricts a selected executable to the network interface that Windows currently identifies as the default route.

Example:

- Ethernet is the current Windows default connection.
- Wi-Fi is also connected.
- Locking an app to Ethernet creates rules that prevent that app from using the other active interface.

### Safety check

Auto Scheduler accepts only the connection that Windows reports as the current default. This prevents the app from being locked to a connected adapter that has no usable default route.

### Not supported

Adapter lock does not:

- Reroute an app to a non-default Wi-Fi or Ethernet connection.
- Force Chrome through Wi-Fi while Telegram uses Ethernet when Windows has selected only one default route.
- Combine bandwidth from two connections.
- Create a VPN, proxy, routing table, or packet-forwarding service.

Windows can keep Wi-Fi and Ethernet connected at the same time, but normal applications usually follow Windows routing metrics and the current best route. Firewall interface rules can restrict interfaces; they cannot create a missing per-app route.

### Apply adapter lock

1. Connect the required adapters in Windows.
2. Confirm which connection Windows uses as the current default route.
3. Open **Adapter lock**.
4. Select one controllable application.
5. Select the adapter marked as current default.
6. Apply the lock.
7. Test the application.

Restore the selected app if it loses connectivity or the default route later changes.

## Windows Update

The Windows Update tab creates a separate Auto Scheduler-owned firewall rule group for Windows Update-related traffic.

- **Block Windows Update:** applies the managed block rules.
- **Restore Windows Update:** removes those Auto Scheduler rules and returns traffic to normal Windows settings.

This feature does not disable Windows services, rewrite update policy, or remove rules owned by other software.

## Verify a change

After applying a rule:

1. Read the confirmation message.
2. Check the application's Current rule column.
3. Confirm the application appears under Active rules.
4. Close and reopen Network control.
5. Confirm the rule is still listed.
6. Test the application with a known online action.

## Undo and recovery

Preferred recovery order:

1. Restore the selected active rule.
2. Restore all active Auto Scheduler app rules if the affected app is unclear.
3. Restore Windows Update from its own tab when applicable.
4. Close and reopen the Network window to refresh state.
5. Uninstall Auto Scheduler if a full product cleanup is required.

The v1.0.3 uninstaller asks for administrator permission and removes Auto Scheduler-owned app and Windows Update firewall rules.

## Troubleshooting network rules

### Application still has internet after block

- Confirm the selected executable is the process making the connection.
- Close and reopen the application after applying the rule.
- Check whether the application uses a helper executable in another folder.
- Refresh App rules and inspect Current rule.
- Confirm an Auto Scheduler entry appears under Active rules.

### Application has no internet after adapter lock

- Confirm the selected connection is still the Windows default route.
- Restore the active rule.
- Let Windows choose the working default connection.
- Reapply only after the intended connection is confirmed as default.

### App is missing or unavailable

- Select Refresh.
- Start the application once, then refresh again.
- Check whether Windows installed it as a packaged app with no controllable executable.
- Use the app's actual desktop executable when one exists.

### UAC was cancelled

No firewall change is applied. Open Network again and approve UAC only when you intend to manage rules.

## Rule ownership and privacy

Auto Scheduler identifies only rule groups that use its managed display-name prefixes. It does not remove unrelated firewall rules. Application inventory and rule state are read from the local Windows PC.
