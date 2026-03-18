# KB020 — Slow Computer Performance

Category: Software | Severity: Low | Est. resolution: 20 minutes

## Symptoms
— PC takes long time to boot or open applications
— General sluggishness across all tasks
— Fan running loudly or constantly

## Root Cause
Too many startup programs, low disk space, high RAM usage, malware, or aging hardware.

## Resolution Steps
1. Open Task Manager (Ctrl+Shift+Esc) → Performance tab — check CPU, Memory, Disk usage. Note which is at 100%
2. If Disk at 100%: check for Windows Update running in background — wait 30 minutes and retry
3. Disable unnecessary startup programs: Task Manager → Startup tab → right-click → Disable non-essential items
4. Check disk space: if C: drive under 10% free, help user clear Downloads folder and empty Recycle Bin
5. Run Disk Cleanup: search "Disk Cleanup" → select C: → also click "Clean up system files"
6. Run a full antivirus scan to rule out malware
7. If RAM consistently above 90%: document for hardware upgrade request

## Verification
Restart PC and confirm boot time is under 60 seconds. Open 3 applications simultaneously and confirm acceptable response time.

## Prevention / Notes
PCs over 4 years old with less than 8 GB RAM should be flagged for refresh cycle. Document hardware specs in the ticket for the asset management team.