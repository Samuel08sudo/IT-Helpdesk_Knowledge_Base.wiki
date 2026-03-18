# KB007 — Printer Offline or Not Printing

Category: Hardware | Severity: Medium | Est. resolution: 10 minutes

## Symptoms
— Printer shows "Offline" in Windows
— Print jobs queued but nothing prints
— Error: "Printer not responding"

## Root Cause
Print spooler service stuck, printer set to "Use Printer Offline" mode, network connectivity issue, or paper/toner jam.

## Resolution Steps
1. Physically check printer: power on, no paper jam, sufficient toner, no error lights
2. On the user's PC: Settings → Printers & Scanners → select printer → Open queue
3. In printer window: Printer menu → uncheck "Use Printer Offline" if ticked
4. Cancel all queued print jobs: Printer menu → Cancel All Documents
5. Restart Print Spooler: open Services (services.msc) → find Print Spooler → right-click → Restart
6. If network printer: ping the printer IP to confirm network connectivity
7. Remove and re-add the printer if all above fails

## Verification
Print a test page: Printer properties → Print Test Page.

## Prevention / Notes
If Print Spooler keeps crashing, check for corrupted print drivers. Clear C:\Windows\System32\spool\PRINTERS folder contents while Spooler is stopped.
