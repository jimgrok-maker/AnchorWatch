# AnchorWatch

Android GPS anchor alarm for overnight watches.

Drop the hook on your current GPS fix, set a swing radius, and keep a live OpenStreetMap view of the boat track inside the circle. If the boat stays outside the circle long enough to beat GPS jitter, the phone rings on the alarm stream and vibrates.

No Google Maps key. No account. No ads. Location never leaves the phone.

## Features

- Settable swing radius in feet or meters (20-500 ft)
- Map with hook, boat, radius circle, and track
- Foreground service so the watch keeps running with the screen off
- Dwell timer (3-20 s, default 8 s) before the alarm to cut false wakes
- Shows GPS accuracy so you can size the circle as rode + 2x GPS error; fixes worse than 30 m accuracy are treated as too unreliable to drop the hook on
- Test alarm, silence, and weigh-anchor from the app or the notification
- Dark night-watch UI

## Install the APK

1. On the phone, open the [Releases page](https://github.com/jimgrok-maker/AnchorWatch/releases) and download `AnchorWatch-<version>.apk` from the latest release
2. Open the downloaded APK
3. If Android asks, allow your browser or file manager to **install unknown apps** (install from unknown sources)
4. Tap **Install**

Starting with 1.0.14, release APKs are signed with the AnchorWatch release key. If you previously installed a build from an Actions artifact (signed with the debug key), Android will refuse to update it: uninstall the old app first, then install the release. Your settings will be reset. Future releases will install over 1.0.14 and later as normal updates.

Each release is also built by GitHub Actions; the **AnchorWatch** artifact on the [Actions](https://github.com/jimgrok-maker/AnchorWatch/actions) page is the same build, but artifacts expire and need a GitHub login to download.

## First-night setup

Android will try to sleep GPS. Before you turn in:

1. Install the app from [Releases](https://github.com/jimgrok-maker/AnchorWatch/releases) (see above) and allow installs from unknown sources
2. Grant **precise location** (not approximate)
3. Tap **All-the-time location** and set Location permission to **Allow all the time**
4. Allow **notifications** so the watch status and alarm alerts can show
5. On Android 14 and later, allow **full-screen alerts** (the full-screen status light in the app opens that setting) so the alarm can light up a locked screen
6. Tap **Ignore battery saver** and allow unrestricted battery (disable battery optimization for AnchorWatch)
7. Keep the phone **charging** overnight
8. Set the swing radius to **50 ft or more**; smaller circles need very tight GPS and can false-alarm or sit waiting for a good fix
9. Wait for a GPS lock, set the radius, tap **Drop anchor**
10. Test the alarm: tap the bell (**Test alarm**) and check it is loud enough with the screen off, then, at the dock, walk the phone out past the circle and confirm the real alarm sounds
11. Test the GPS-lost warning: turn location off during a watch and confirm you get the warning, then turn it back on
12. Keep the **volume up** (alarm volume, not just media) and use Do Not Disturb settings that still allow alarms
13. For the first few nights, run AnchorWatch **alongside a backup alarm** or a second device

Leave the phone where it can see sky - not down in a closed locker.

## Build locally

Open the project in Android Studio (Ladybug / Koala or newer) or run:

```
./gradlew :app:assembleRelease
```

APK lands at `app/build/outputs/apk/release/app-release.apk`.

Without a release keystore the release build is signed with the debug key. To sign with a release key, set `KEYSTORE_PATH`, `KEYSTORE_PASSWORD`, `KEY_ALIAS` and `KEY_PASSWORD` as environment variables or Gradle properties. GitHub Actions uses the repository secrets of the same names.

## How the alarm decides

Distance is great-circle from the stored hook to the latest GPS fix. The watch only alarms after the boat has been outside the circle for the dwell time. Silencing stops the sound; it does not weigh anchor. Weighing anchor stops the service.

## Disclaimer

AnchorWatch is a skipper aid only. It is **not a substitute for a proper anchor watch** or for good seamanship. It comes with **no warranty** of any kind (see the license). GPS, the phone, its battery, Android, or the app itself can fail, be killed, or lose signal, and the alarm may not sound. **Use it at your own risk.** Always keep a backup alarm or a second means of watch, and never rely on this app alone to keep your boat, crew, or others safe.

## License

AnchorWatch is free software, licensed under the [GNU General Public License v3.0](LICENSE) (GPL-3.0).
