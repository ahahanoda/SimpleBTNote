# SimpleBTNote

A tiny note app for old Android devices, made for a request on r/androidafterlife:
move notes from an old phone to a newer one over Bluetooth.

- Runs on Android 1.5 (API 3) and later
- Pure Java, no libraries, English and Japanese
- Auto-saves when you leave the app

## Bluetooth support on old versions

SimpleBTNote hands a `.txt` file to the system share menu; it does not implement Bluetooth itself.
Stock Android 1.5 and 1.6 have no Bluetooth file sending. There you need a vendor ROM or a
third-party file transfer app that accepts shared files. Otherwise, copy the file from
`SimpleBTNote/` on the SD card (it is written there when you tap Send).

## Direct transfer (no other apps needed)

The receiving device needs Android 2.0+. The sender can be Android 1.5+.

1. Pair the two devices in Bluetooth settings.
2. On the receiving device, tap **Receive**.
3. On the sending device, tap **Send**, choose **Direct to SimpleBTNote** and pick the device.

On Android 1.5/1.6 this relies on hidden system APIs, so it may not work on every ROM, and
finding the receiver can take a little while.

## Sharing as a file

Choose **System share** to send a `.txt` file through another app.

## Download

Open **Actions**, pick the latest successful **Build APK** run and download the `SimpleBTNote`
artifact (GitHub sign-in required; it is a zip containing the APK).

## License

MIT
