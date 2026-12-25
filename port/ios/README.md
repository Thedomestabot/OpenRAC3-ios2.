# OpenRAC: Up Your Arsenal on iPhone and iPad

It's not on the App Store. There are two ways to get it on your iPhone or iPad:

- **Sideload the IPA.** AltStore, SideStore or Sideloadly signs the `.ipa` from GitHub Actions / Releases with your Apple ID and installs it. See [Sideloading the IPA](#sideloading-the-ipa).
- **Build it yourself** on a Mac and install it over a cable or Wi-Fi, signed with your own Apple ID. See [Building it yourself](#building-it-yourself).

## What you need

- **iOS 17 or newer.**
- **Your own disc image** as a `.iso`:
  - `rac3-ntsc` (default): *Ratchet & Clank: Up Your Arsenal* NTSC-U (`SCUS_973.53`)
  - `rac3-pal`: *Ratchet & Clank 3* PAL (`SCES_524.56`)
- **About 10–12 GB free** on your phone during setup (disc image + unpacked disc files + extracted levels).
- **A controller is optional.** There are touch controls, and MFi, Xbox, DualShock 4 and DualSense controllers work too.

## Building it yourself

### What you need

- **A Mac with Xcode** (from the App Store). Open it once so it can finish installing.
- **CMake, Ninja, LLVM (`llvm-ar`) and Python 3.14.** With [Homebrew](https://brew.sh):
  ```bash
  brew install cmake ninja llvm python@3.14
  ```
- **An Apple ID.** A free one works (7-day expiry); a paid Apple Developer account signs for a year.
- **A cable**, the first time. After that it installs over Wi-Fi as long as your device and Mac are on the same network.

You don't need your disc on the Mac. You give it to the app on your phone.

### 1. Get the code

```bash
git clone https://github.com/Thedomestabot/OpenRAC3-ios2..git
cd OpenRAC3-ios2.
git submodule update --init --depth 1 -- games/rac3/decomp
python3 tools/sources.py apply rac3/decomp
```

### 2. Set up signing

1. Plug your iPhone into the Mac and tap **Trust** on the phone
2. On the phone, turn on **Developer Mode**: Settings → Privacy & Security → Developer Mode
3. In Xcode, sign in with your Apple ID: Xcode → Settings → Accounts → **+**
4. Make a throwaway app so Xcode creates a signing profile for your phone (File → New → Project → iOS → App, pick your team, set a bundle identifier like `com.yourname.openrac`, Run once, then delete it).

### 3. Build and install

```bash
python3 tools/build_ios.py rac3-ntsc --device --setup --install --bundle-id com.yourname.openrac
```

Replace `rac3-ntsc` with `rac3-pal` if your disc is the PAL version (`SCES_524.56`).

If the app won't open and says the developer isn't trusted, go to Settings → General → VPN & Device Management, tap your Apple ID and trust it.

### 4. Add your game

1. Put your `.iso` on your phone (AirDrop, iCloud Drive, Files, or Finder / Apple Devices)
2. Open OpenRAC
3. Tap **Choose disc image…** and pick it (or **Use** if you placed it in the app's Documents folder)
4. Wait while it extracts the disc and builds the levels. Keep the app open; the screen stays on by itself
5. The game starts when it's done

If something goes wrong, check `setup.log` in Files → On My iPhone → OpenRAC → `data`.

## Sideloading the IPA

1. Download `OpenRAC_rac3-ntsc_<version>_ios.ipa` from [Actions](https://github.com/Thedomestabot/OpenRAC3-ios2./actions/workflows/ios-release.yml) or [Releases](https://github.com/Thedomestabot/OpenRAC3-ios2./releases)
2. Sideload it with **[AltStore](https://altstore.io)**, **[SideStore](https://sidestore.io)**, or **[Sideloadly](https://sideloadly.io)**
3. On the phone, trust it: Settings → General → VPN & Device Management → your Apple ID → Trust. Enable Developer Mode if asked
4. Add your game: see [step 4](#4-add-your-game) above

### Making the IPA

```bash
python3 tools/build_ios.py rac3-ntsc --device --ipa build/ios/ipa/OpenRAC.ipa
```

This builds the app without a disc, with the on-device setup screen, signs it ad hoc, and packs it as an `.ipa`. The GitHub workflow (`.github/workflows/ios-release.yml`) does the same automatically.

More detail on every flag is in [docs/port/IOS.md](../../docs/port/IOS.md).
