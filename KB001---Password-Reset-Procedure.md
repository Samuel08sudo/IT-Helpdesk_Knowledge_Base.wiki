
# KB001 — Password Reset Procedure

Category: Account & Access | Severity: High | Est. resolution: 5 minutes

## Symptoms
— User cannot log into Windows or web applications
— Error: "The username or password is incorrect"
— User reports forgetting their password

## Root Cause
Password has expired per domain policy, user has forgotten it, or it was manually reset by another admin and not communicated to the user.

## Resolution Steps
Verify user identity — confirm full name, department, and employee ID before any reset
Open Active Directory Users and Computers on DC01
Locate the user account in the _USERS OU
Right-click the user → Reset Password
Enter a temporary password: Temp@[Month][Year] e.g. Temp@March2026
Tick "User must change password at next logon"
Click OK
Communicate the temporary password to the user via phone — never email
Confirm user can log in successfully with the temporary password
## Verification
User confirms successful login and completes the forced password change prompt.

## Prevention / Notes
Remind user of the 90-day password policy. If this is a recurring request from the same user, consider enrolling them in Self-Service Password Reset (SSPR). Escalate to senior admin if account shows signs of compromise.

