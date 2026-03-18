# KB014 — Cannot Send or Receive Email

Category: Microsoft 365 | Severity: High | Est. resolution: 10 minutes

## Symptoms
— Sent emails stuck in Outbox
— Bounced email with NDR (non-delivery report)
— Cannot receive email from external senders

## Root Cause
Mailbox storage quota reached, account licence removed, blocked by spam filter, or M365 outage.

## Resolution Steps
1. Check M365 Admin Centre for service health issues
2. Check mailbox quota: M365 Admin → Users → select user → Mail tab — if over limit, help user archive or delete emails
3. Confirm M365 licence is still assigned to the user
4. If NDR received: read the error code — 550 5.1.1 means recipient doesn't exist; 550 5.7.1 means blocked by policy
5. Check if user is in the spam blocked senders list in Exchange Admin Centre
6. Test sending from Outlook Web App (outlook.office.com) to rule out local Outlook issue

## Verification
Send and receive a test email from both Outlook desktop and Outlook Web App.

## Prevention / Notes
Set mailbox quota warnings at 90% to alert users before they hit the limit.