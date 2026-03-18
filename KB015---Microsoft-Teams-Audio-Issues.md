# KB015 — Microsoft Teams Audio Issues

Category: Microsoft 365 | Severity: Medium | Est. resolution: 10 minutes

## Symptoms
— Other participants cannot hear the user
— User cannot hear others
— Echo, crackling, or distorted audio during calls

## Root Cause
Wrong audio device selected in Teams, outdated audio driver, Teams not granted microphone permission, or hardware fault.

## Resolution Steps
1. In Teams: click profile picture → Settings → Devices — confirm correct microphone and speaker are selected
2. Click "Make a test call" in Teams Settings → Devices to test audio without calling anyone
3. Check Windows sound settings: right-click speaker icon → Sound Settings — confirm correct default input/output devices
4. Check microphone permission: Settings → Privacy → Microphone → confirm Teams is allowed
5. Update audio driver: Device Manager → Sound, video and game controllers → right-click → Update driver
6. Clear Teams cache: close Teams → navigate to %appdata%\Microsoft\Teams → delete Cache folder → reopen Teams

## Verification
Make a test call in Teams and confirm both microphone and speaker are working clearly.

## Prevention / Notes
Echo is usually caused by the microphone picking up speaker output. A headset eliminates this entirely — recommend to users with open-plan desk setups.