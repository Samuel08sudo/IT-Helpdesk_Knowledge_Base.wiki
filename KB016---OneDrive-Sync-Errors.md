
# KB016 — OneDrive Sync Errors

Category: Microsoft 365 | Severity: Medium | Est. resolution: 10 minutes

## Symptoms
— OneDrive icon shows red X or yellow warning
— Files not syncing between devices
— Error: "There's a problem with your OneDrive"

## Root Cause
File name contains illegal characters, file path too long, storage quota exceeded, or authentication issue.

## Resolution Steps
1. Click the OneDrive icon in the system tray → View sync problems — note the specific files listed
2. Check for illegal characters in file names: \ / : * ? " < > | — rename files if found
3. Check total file path length — Windows has a 260 character limit. Move files to a shorter path
4. Check OneDrive storage quota at onedrive.com — if full, delete or move files
5. Sign out and back in: OneDrive system tray → Settings → Account → Unlink this PC → sign back in
6. Reset OneDrive: open Run (Win+R) → type %localappdata%\Microsoft\OneDrive\onedrive.exe /reset

## Verification
Modify a test file and confirm it syncs within 2 minutes on another device or at onedrive.com.

## Prevention / Notes
Advise users not to save files with special characters. The reset command is safe — it does not delete any files.
