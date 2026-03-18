# KB019 — BitLocker Recovery Key Request

Category: Software | Severity: High | Est. resolution: 10 minutes

## Symptoms
— Blue screen asking for BitLocker Recovery Key on startup
— Triggered after hardware change, BIOS update, or failed Windows update
— User cannot access their PC without the 48-digit key

## Root Cause
BitLocker detected a change in the boot environment (hardware, firmware, or BIOS change) and locked the drive as a security measure.

## Resolution Steps
1. Verify user identity thoroughly before providing any recovery key
2. If device is domain-joined: open Active Directory Users and Computers → find the computer account → right-click → Properties → BitLocker Recovery tab → copy the 48-digit key
3. If stored in Azure AD / Entra ID: M365 Admin → Devices → find device → BitLocker keys
4. Read the key to the user over the phone — never send via email or Teams message
5. After user regains access: investigate what triggered the lockout (recent BIOS update, RAM change etc.)
6. Suspend BitLocker before any planned hardware maintenance: Manage-bde -protectors -disable C:

## Verification
User confirms PC boots fully into Windows without the recovery screen.

## Prevention / Notes
Always suspend BitLocker before BIOS updates or hardware changes. Recovery keys must never be sent electronically — voice only.
