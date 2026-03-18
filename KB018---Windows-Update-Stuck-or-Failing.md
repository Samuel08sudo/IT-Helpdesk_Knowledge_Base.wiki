# KB018 — Windows Update Stuck or Failing

Category: Software | Severity: Low | Est. resolution: 20 minutes

## Symptoms
— Windows Update stuck at 0% or a specific percentage for over 30 minutes
— Error codes: 0x80070002, 0x8007000d, 0x80073712
— Update downloads but fails to install

## Root Cause
Corrupted Windows Update cache, Windows Update service stopped, or insufficient disk space.

## Resolution Steps
1. Check disk space — Windows Update needs at least 10 GB free: This PC → check C: drive
2. Run Windows Update Troubleshooter: Settings → Update & Security → Troubleshoot → Windows Update → Run
3. Stop Windows Update service and clear cache (run as Admin in Command Prompt):
- net stop wuauserv
- net stop cryptSvc
- net stop bits
- ren C:\Windows\SoftwareDistribution SoftwareDistribution.old
- net start wuauserv
- net start cryptSvc
- net start bits
4. Retry Windows Update after clearing cache
5. If specific error code persists, run: sfc /scannow in Admin Command Prompt

## Verification
Windows Update shows "You're up to date" with no pending updates.

## Prevention / Notes
Ensure devices have adequate free disk space as a standing maintenance task. Updates requiring restart should be scheduled for out-of-hours.
