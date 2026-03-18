
# KB009 — No Internet Connection

Category: Network | Severity: High | Est. resolution: 10 minutes

## Symptoms
— Browser shows "No internet" or "ERR_NAME_NOT_RESOLVED"
— Network icon shows yellow exclamation or red X
— Can access some sites but not others

## Root Cause
DHCP failure, DNS resolution failure, network adapter issue, or ISP/infrastructure outage.

## Resolution Steps
1. Check if the issue is isolated to one user or affecting multiple — if multiple, escalate to network team immediately
2. Open Command Prompt → type ipconfig — confirm IP is not 169.254.x.x (APIPA — means DHCP failed)
3. Run ping 8.8.8.8 — if replies: network works, DNS is the issue. If timeout: network connectivity issue
4. Run ipconfig /release then ipconfig /renew to get a fresh DHCP lease
5. Run ipconfig /flushdns to clear DNS cache
6. Disable and re-enable network adapter: Device Manager → Network Adapters → right-click → Disable → Enable
7. Restart the PC as a last resort before escalating

## Verification
Run ping google.com — confirm replies with hostname resolution. Open browser and confirm sites load.

## Prevention / Notes
If multiple users report simultaneously, do not troubleshoot individually — escalate to network team as infrastructure issue.