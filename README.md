# Narwall

Narwall is an open-source Android toolkit for wireless and hardware experiments, built for learning and for testing your own devices.

## Features

- BLE scanner: nearby devices, signal strength, services
- Wi-Fi analyzer: channels and signal overview
- LAN scanner: devices and open ports on networks you own
- NFC reader for your own tags
- IR remote with a built-in database

<!-- Remove or edit any feature that isn't in this build. -->

## Download

Download `Narwall-1_3.apk` from the [Releases page](https://github.com/YOUR_USERNAME/narwall/releases).

**Version:** 1.3
**SHA-256:** `PASTE_HASH_HERE`

To generate the hash on your computer:
- Windows (PowerShell): `Get-FileHash Narwall-1_3.apk -Algorithm SHA256`
- macOS/Linux: `shasum -a 256 Narwall-1_3.apk`

## Installation

1. Download the APK on your Android device.
2. When prompted, allow installs from your browser or file manager.
3. Open the APK and follow the prompts.

Narwall isn't distributed through the Google Play Store, so Android will show a warning for apps from outside it.

## Requirements

- Android 8.0 or newer (confirm this against your `minSdkVersion`)
- Hardware features depend on your device (for example, an IR blaster for the IR remote)

## Authorized use only

Use Narwall only on devices and networks you own or have explicit permission to test. Unauthorized use may violate laws and third-party rights. The authors are not responsible for misuse.

## Building from source

```bash
git clone https://github.com/YOUR_USERNAME/narwall.git
cd narwall
./gradlew assembleRelease
```

## License

Add your license here, such as GPLv3 or MIT, and include a `LICENSE` file.
