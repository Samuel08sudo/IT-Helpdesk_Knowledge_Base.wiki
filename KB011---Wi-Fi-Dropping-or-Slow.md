# KB011 — Wi-Fi Dropping or Slow

Category: Network | Severity: Medium | Est. resolution: 10 minutes

## Symptoms
— Wi-Fi disconnects intermittently
— Very slow speeds despite full signal bars
— Cannot connect to a specific Wi-Fi network

## Root Cause
Driver issue, channel congestion on the access point, power management turning off the adapter, or weak signal from distance/interference.

## Resolution Steps
1. Check signal strength — move closer to access point to test if distance is the issue
2. Disable Wi-Fi power management: Device Manager → Network Adapters → Wi-Fi adapter → Properties → Power Management → untick "Allow computer to turn off this device to save power"
3. Update Wi-Fi driver via Device Manager → right-click adapter → Update driver
4. Forget and reconnect to the Wi-Fi network: Settings → Network → Wi-Fi → Manage known networks → Forget → reconnect
5. Run netsh wlan show all to see channel congestion — report to network team if many networks on same channel
6. If building-wide: escalate to network team to check access point logs

## Verification
Run speed test at speedtest.net — confirm speeds are acceptable for the user's role.

## Prevention / Notes
Power management is the most commonly overlooked cause of intermittent drops on laptops. Always check this first.