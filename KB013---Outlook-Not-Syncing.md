
# KB013 — Outlook Not Syncing

Category: Microsoft 365 | Severity: High | Est. resolution: 15 minutes

## Symptoms
— Emails not appearing or delayed
— Status bar shows "Disconnected" or "Trying to connect..."
— Send/Receive errors

## Root Cause
Corrupted Outlook profile, OST file corruption, authentication token expired, or M365 service issue.

## Resolution Steps
1. Check M365 service health at admin.microsoft.com — confirm no active outage
2. Restart Outlook completely — File → Exit, then reopen
3. Check internet and VPN connectivity (KB009/KB010)
4. Remove and re-add the M365 account: File → Account Settings → remove account → Add Account → enter email
5. If OST file corrupted: close Outlook → navigate to %localappdata%\Microsoft\Outlook → rename .ost file to .old → reopen Outlook (rebuilds the file)
6. Run Outlook repair: Control Panel → Programs → Microsoft 365 → Change → Quick Repair

## Verification
Send a test email to the user's account from another address — confirm it arrives within 2 minutes.

## Prevention / Notes
OST files larger than 50 GB are prone to corruption. Advise users to archive old emails regularly.