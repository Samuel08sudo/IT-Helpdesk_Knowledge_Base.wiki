
# KB003 — New User Account Setup

Category: Account & Access | Severity: High | Est. resolution: 15 minutes

## Symptoms
— New employee starting — no IT account exists yet
— Manager submits new hire request via ticketing system

## Root Cause
Standard onboarding process — not an error. Triggered by HR notifying IT of a new hire.

## Resolution Steps
Confirm start date, full name, department, job title, and manager from the ticket
Open Active Directory Users and Computers → _USERS OU → New → User
Create account: First name, Last name, username format f.lastname
Set temporary password, tick "User must change at next logon"
Add user to appropriate security groups based on department
Assign Microsoft 365 licence in M365 Admin Centre
Create Outlook mailbox — allow 15–30 minutes to provision
Prepare workstation: image machine, join to domain, install required software
Email manager with login credentials and workstation details
## Verification
Confirm user can log into domain, access email, and connect to required network drives.

## Prevention / Notes
Requests should be submitted at least 48 hours before start date. Same-day requests may not allow full setup completion.
 browser