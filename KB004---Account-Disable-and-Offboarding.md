
# KB004 — Account Disable and Offboarding

Category: Account & Access | Severity: High | Est. resolution: 10 minutes

## Symptoms
— Employee leaving the organisation — account must be secured immediately
— HR or manager submits offboarding request

## Root Cause
Standard offboarding process — security requirement.

## Resolution Steps
1. Confirm last working day and employee name from ticket — verify with HR if unclear
2. On last working day (or immediately if termination): open AD Users and Computers
3. Right-click user → Disable Account
4. Move account from _USERS to a Disabled_Accounts OU (create if needed) for audit trail
5. Remove from all security groups
6. In M365 Admin: block sign-in, remove licence, set auto-reply on mailbox
7. Forward mailbox to manager for 30 days if requested
8. Revoke any VPN certificates or MFA tokens
9. Document all steps taken in the ticket before closing

## Verification
Attempt to log in as the disabled user — login should be denied with "account disabled" message.

## Prevention / Notes
Never delete an account immediately — disable and retain for 30 days minimum for compliance. Only delete after confirmation from HR.
