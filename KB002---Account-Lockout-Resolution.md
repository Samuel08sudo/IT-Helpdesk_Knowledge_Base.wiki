
# KB002 — Account Lockout Resolution

Category: Account & Access | Severity: High | Est. resolution: 3 minutes

## Symptoms
— Error: "Your account has been locked out. Please contact your administrator."
— User cannot log in despite using correct password
— Multiple failed login attempts recorded

## Root Cause
Domain policy locks accounts after a set number of failed login attempts (typically 5). Common causes: user typed wrong password repeatedly, a device still trying to authenticate with an old cached password (e.g. phone, tablet), or a mapped drive using outdated credentials.

## Resolution Steps
1. Open Active Directory Users and Computers
2. Find the user account → right-click → Properties
3. Click the Account tab → tick "Unlock account" checkbox → click OK
4. Ask user: "Do you have any other devices — phone, tablet, home PC — signed in with your work account?"
5. If yes: have them update saved credentials on those devices first before logging back in
6. Confirm user can log in successfully

## Verification
User confirms successful login. Monitor for repeat lockout within 30 minutes — if it recurs, a device is still authenticating with old credentials.

## Prevention / Notes
If account locks out repeatedly, use Event Viewer on DC01 to identify which device is triggering the lockouts. Filter Security log for Event ID 4740.

