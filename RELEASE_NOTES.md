## EarMic 2.10

Everything since 2.7.

### New
- **Keep waiting in the background for earphones** (on by default). EarMic stays ready after your earphones disconnect, so it never misses them coming back. The notification stays and says "Waiting for earphones". Turn it off to get the old behaviour, where EarMic stops when the earphones disconnect.
- **Leave out these devices** now lists every paired Bluetooth device (PC, watch, car...), not only audio ones.

### Fixed
- EarMic no longer switches the mic to a device you left out, for example a PC that offers call audio.
- The notification no longer shows an old saved name, and it only updates when something actually changed, so it stops refreshing.
- A dead notification can no longer stay on screen after the service stops.
- The mic is released when your earphones disappear, and taken again when they return.
- Always on mode no longer keeps retrying every 2 seconds while the earphones are away.

### Notes
- Tested on Android 16 (Redmagic 11 Pro). Android 8 to 11 is supported but untested.
- If your phone stops EarMic in the background, allow Auto-start, Secondary launch and Background running for EarMic in the phone's settings.
- Installs over the previous version.
