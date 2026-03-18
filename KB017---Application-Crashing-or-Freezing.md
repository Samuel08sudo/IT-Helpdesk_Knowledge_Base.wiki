# KB017 — Application Crashing or Freezing

Category: Software | Severity: Medium | Est. resolution: 15 minutes

## Symptoms
— Application closes unexpectedly with or without an error
— Application becomes unresponsive — spinning wheel or "Not Responding"
— Crash only happens with specific files or actions

## Root Cause
Corrupted application files, insufficient RAM, conflicting software, outdated application version, or corrupted user profile.

## Resolution Steps
1. Restart the application and attempt to reproduce — note exact steps that cause the crash
2. Check Windows Event Viewer: Windows Logs → Application → look for Error entries matching the crash time
3. Update the application to the latest version
4. Run a repair: Control Panel → Programs → select app → Change → Repair
5. Check available RAM: Task Manager → Performance — if over 90%, close background apps
6. Test with a new Windows user profile to rule out profile corruption
7. Uninstall and reinstall the application as last resort

## Verification
Perform the action that previously caused the crash — confirm stable operation for 10 minutes.

## Prevention / Notes
Document the Event Viewer error code in the ticket — it speeds up escalation significantly if reinstall doesn't resolve.
