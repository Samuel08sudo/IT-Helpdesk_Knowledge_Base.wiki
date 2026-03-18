# KB010 — VPN Connection Issues

Category: Network | Severity: High | Est. resolution: 15 minutes

## Symptoms
— VPN client fails to connect or times out
— VPN connects but disconnects after a few minutes
— Can connect to VPN but cannot reach internal resources

## Root Cause
Outdated VPN client, incorrect DNS settings, firewall blocking VPN ports, or expired user certificate.

## Resolution Steps
1. Confirm internet is working first — VPN cannot connect without base connectivity
2. Check VPN client version — update to latest if outdated
3. Ask user to disconnect, wait 30 seconds, reconnect
4. Check Windows Firewall is not blocking the VPN application
5. Try connecting on a different network (phone hotspot) to rule out home router blocking VPN ports
6. Reinstall VPN client if version is current but still failing
7. Check if user's MFA token or certificate has expired — reissue if necessary

## Verification
User confirms stable VPN connection and can access internal resources (file server, intranet).

## Prevention / Notes
VPN issues on home networks are often caused by ISPs blocking port 1194 (OpenVPN) or 443. Switching VPN protocol to TCP 443 often resolves this.