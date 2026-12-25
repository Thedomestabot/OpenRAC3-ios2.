<h1 align="center">OpenRAC: Up Your Arsenal for iPhone and iPad</h1>

<p align="center">
  <strong>Ratchet &amp; Clank: Up Your Arsenal on your iPhone and iPad, running natively.</strong><br>
  The PS2 game, decompiled back into C and built for iOS with Metal. Not an emulator.
</p>

<p align="center">
  <a href="https://github.com/Thedomestabot/OpenRAC3-ios2./actions/workflows/ios-release.yml"><img src="https://github.com/Thedomestabot/OpenRAC3-ios2./actions/workflows/ios-release.yml/badge.svg" alt="iOS IPA build"></a>
  <a href="https://github.com/OpenRAC/OpenRAC"><img src="https://img.shields.io/badge/based%20on-OpenRAC-e8a317" alt="Based on OpenRAC"></a>
  <a href="https://git.openrac.dev/OpenRAC/rac3-decomp"><img src="https://img.shields.io/badge/decomp-rac3--decomp-e8a317" alt="rac3-decomp"></a>
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="port/ios/README.md">Build it yourself</a> ·
  <a href="#add-your-game">Add your game</a> ·
  <a href="#playing">Playing</a> ·
  <a href="#credits">Credits</a>
</p>

## What is this?

This is an iPhone and iPad port of [OpenRAC](https://github.com/OpenRAC/OpenRAC) adapted for **Ratchet & Clank: Up Your Arsenal** (using [rac3-decomp](https://git.openrac.dev/OpenRAC/rac3-decomp) and OpenRAC's pure-C single-player and multiplayer build), based on [SubhanHabib/OpenRAC-iOS](https://github.com/SubhanHabib/OpenRAC-iOS). It runs the actual game code natively on your device. No emulator involved.

- **Supported targets:**
  - `rac3-ntsc` (default): *Ratchet & Clank: Up Your Arsenal* NTSC-U (`SCUS_973.53`)
  - `rac3-pal`: *Ratchet & Clank 3* PAL (`SCES_524.56`)
- **Game files are not included.** You bring your own disc image (`.iso`) and the app sets it up on your device.

## Install

It's not on the App Store. There are two ways to get it on your iPhone or iPad:

- **Sideload the IPA.** Every build produces `OpenRAC_rac3-ntsc_<version>_ios.ipa` in [GitHub Actions](https://github.com/Thedomestabot/OpenRAC3-ios2./actions/workflows/ios-release.yml) (and on tagged [releases](https://github.com/Thedomestabot/OpenRAC3-ios2./releases)). Install it with [AltStore](https://altstore.io), [SideStore](https://sidestore.io) or [Sideloadly](https://sideloadly.io), which sign it with your Apple ID.
- **Build it yourself.** Build it on a Mac and install it signed with your own Apple ID. [port/ios/README.md](port/ios/README.md) walks you through it.

Either way you need iOS 17 or newer. On a free Apple ID the app stops opening after 7 days. Re-sign or rebuild it with the same tool/bundle ID, and your saves and game data stay.

## Add your game

You need a disc image of *Ratchet & Clank: Up Your Arsenal* matching the build you installed (by default NTSC-U `SCUS_973.53`) as a `.iso` file, plus about 10–12 GB free on your device during setup.

1. Put your `.iso` on your device (AirDrop, iCloud Drive, Files, or the Finder / Apple Devices app)
2. Open OpenRAC
3. Tap **Choose disc image…** and pick your `.iso`
   - If you copied it into the app's folder (Files → On My iPhone → Ratchet & Clank: Up Your Arsenal (NTSC)), you'll get a **Use** button for it instead
4. Wait while it extracts the disc and builds all 51 levels. Keep the app open while it's working (the screen stays on by itself).
5. The game starts when it's done.

If you have the PAL disc (`SCES_524.56`), trigger a build for `rac3-pal` from Actions → `ios-release` → **Run workflow**.

If something goes wrong, check `setup.log` in Files → On My iPhone → OpenRAC → `data`.

## Playing

- Hold it sideways
- Touch the screen to bring up the touch controls
- Or connect a controller: MFi, Xbox, DualShock 4 and DualSense all work

## Build it yourself

See [port/ios/README.md](port/ios/README.md). You need a Mac with Xcode and an Apple ID.

For technical details (simulator builds, how the `.ipa` is made, what every flag does), see [docs/port/IOS.md](docs/port/IOS.md).

## Credits

Built on top of [OpenRAC](https://github.com/OpenRAC/OpenRAC) and [SubhanHabib/OpenRAC-iOS](https://github.com/SubhanHabib/OpenRAC-iOS).

Also uses:

- [rac3-decomp](https://git.openrac.dev/OpenRAC/rac3-decomp), the Ratchet & Clank: Up Your Arsenal decompilation
- [MoltenVK](https://github.com/KhronosGroup/MoltenVK), to run Vulkan on Metal
- [SDL](https://github.com/libsdl-org/SDL)
- [Python-Apple-support](https://github.com/beeware/Python-Apple-support) by BeeWare, to run the disc setup on the device

**See:** [CREDITS.md](CREDITS.md) · [LICENSE.md](LICENSE.md) · [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

This is an unofficial fan project. It isn't affiliated with or endorsed by the owners of Ratchet & Clank. All trademarks belong to their owners.
