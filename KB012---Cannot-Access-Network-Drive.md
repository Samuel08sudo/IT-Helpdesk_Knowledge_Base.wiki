# KB012 — Cannot Access Network Drive

Category: Network | Severity: Medium | Est. resolution: 10 minutes

## Symptoms
— Mapped drive shows red X in File Explorer
— Error: "Network path not found" or "Access denied"
— Drive was working previously but stopped after password change

## Root Cause
Cached credentials are outdated (common after password change), user not in correct security group, or network connectivity issue.

## Resolution Steps
1. Check if other network resources are accessible — if nothing works, fix network first (KB009)
2. Open Credential Manager: Control Panel → Credential Manager → Windows Credentials → remove any saved credentials for the file server
3. Disconnect and remap the drive: right-click drive in File Explorer → Disconnect → then Map network drive again
4. If "Access Denied": check user is in the correct AD security group for that share
5. Test by running net use \\servername\sharename in Command Prompt
6. If drive was mapped via Group Policy, run gpupdate /force and restart

## Verification
User can open the drive, read files, and create/edit a test document.

## Prevention / Notes
After any password change, remind users to update saved credentials in Credential Manager on all devices.