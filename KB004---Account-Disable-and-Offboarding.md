
# KB004 — Account Disable and Offboarding

Category: Account & Access | Severity: High | Est. resolution: 10 minutes

## Symptoms
— Employee leaving the organisation — account must be secured immediately
— HR or manager submits offboarding request

## Root Cause
Standard offboarding process — security requirement.

## Resolution Steps
Confirm last working day and employee name from ticket — verify with HR if unclear
On last working day (or immediately if termination): open AD Users and Computers
Right-click user → Disable Account
Move account from _USERS to a Disabled_Accounts OU (create if needed) for audit trail
Remove from all security groups
In M365 Admin: block sign-in, remove licence, set auto-reply on mailbox
Forward mailbox to manager for 30 days if requested
Revoke any VPN certificates or MFA tokens
Document all steps taken in the ticket before closing
## Verification
Attempt to log in as the disabled user — login should be denied with "account disabled" message.

## Prevention / Notes
Never delete an account immediately — disable and retain for 30 days minimum for compliance. Only delete after confirmation from HR.
