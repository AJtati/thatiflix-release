# Thatiflix releases

This repository hosts Thatiflix installers and in-app updates.

## Latest downloads

| Platform | Version | Installer | Release details |
| --- | ---: | --- | --- |
| Mac (Apple Silicon) | 1.0.64 | [Download DMG](https://github.com/AJtati/thatiflix-release/releases/download/macos-arm64-v1.0.64/Thatiflix-1.0.64-arm64.dmg) | [Release](https://github.com/AJtati/thatiflix-release/releases/tag/macos-arm64-v1.0.64) |
| Google TV and Android TV | 0.1.24 | [Download APK](https://github.com/AJtati/thatiflix-release/releases/download/android-tv-v0.1.24/thatiflix-google-tv-0.1.24.apk) | [Release](https://github.com/AJtati/thatiflix-release/releases/tag/android-tv-v0.1.24) |
| Amazon Fire TV | 0.1.24 | [Download APK](https://github.com/AJtati/thatiflix-release/releases/download/android-tv-v0.1.24/thatiflix-fire-tv-0.1.24.apk) | [Release](https://github.com/AJtati/thatiflix-release/releases/tag/android-tv-v0.1.24) |
| Android phone | 0.1.13 | [Download APK](https://github.com/AJtati/thatiflix-release/releases/download/android-mobile-v0.1.13/thatiflix-mobile-0.1.13.apk) | [Release](https://github.com/AJtati/thatiflix-release/releases/tag/android-mobile-v0.1.13) |
| Android tablet | 0.1.13 | [Download APK](https://github.com/AJtati/thatiflix-release/releases/download/android-mobile-v0.1.13/thatiflix-tablet-0.1.13.apk) | [Release](https://github.com/AJtati/thatiflix-release/releases/tag/android-mobile-v0.1.13) |

[Browse Mac releases](https://github.com/AJtati/thatiflix-release/releases?q=macos-arm64) · [Browse TV releases](https://github.com/AJtati/thatiflix-release/releases?q=android-tv) · [Browse phone and tablet releases](https://github.com/AJtati/thatiflix-release/releases?q=android-mobile)

Choose the installer for your device from the [releases page](https://github.com/AJtati/thatiflix-release/releases).

- Google TV and Android TV use the Google TV APK.
- Amazon Fire TV uses the Fire TV APK.
- Android phones and tablets each have their own APK.
- Desktop installers identify the operating system and processor in the file name.

An installed version with the updater enabled can check for newer versions. The update manifest lists each supported installer, its version, its size, and its SHA-256 checksum.

## Source branches and releases

- Merge normal code changes into `main` in the private TV, mobile, or desktop source repo. You can use a release branch there if you want to build from a specific version of the code.
- Build from the tested commit on `main` or the source release branch. Merging to `main` and pushing a release branch currently have no automatic publish step.
- Create the version tag in this public release repo and point it at this repo's `main`. Attach the signed APKs and `update.json` in GitHub Releases. This keeps app source in the private repos. The updater uses the release marked **Latest**.

## Publish with a local release script

Run the command from the private app repository on the build Mac.

| Source repo | Release command |
| --- | --- |
| TV | `./scripts/release-android.py 0.1.4` |
| Mobile | `./scripts/release-android.py 0.1.4` |
| Desktop on macOS | `./scripts/release-macos.py 1.0.43` |

Add `--dry-run` to build and check the installers without publishing. For live releases, sign in once with `gh auth login` and follow the signing setup in each app's README. The command carries forward the other apps' entries in `update.json` and verifies the release before it goes live. The manual steps below are still available.

## Publish an Android update

1. Increase `versionCode` and `versionName` in the source repo. Build the release variants and sign each APK with the same certificate as the installed app.
2. Test an in-place update from the previous version on a device or emulator. Scan the exact signed APKs before upload. Anyone can read the configured TMDB key from these public builds. Keep signing keys, keystores, cloud credentials, and local config files out of the release.
3. Choose a new release tag, such as `android-v0.1.4`. Prepare `update.json` with an entry for each available variant. Use the exact signed file to get its size with `wc -c < filename.apk` and checksum with `shasum -a 256 filename.apk`. Use tag-specific URLs. Carry forward the entries for platforms that are staying on their current versions.
4. Open the [new release form](https://github.com/AJtati/thatiflix-release/releases/new) and select the tag. Attach the signed APKs and `update.json` to the draft. Publish it as **Latest release**.
5. Verify the public feed. On an app with a lower version code, open **Profile** and select **Check for updates**. Approve the installation when Android prompts. An older build that has no feed URL needs a one-time manual install of a build with the updater configured.

| Manifest key | APK variant |
| --- | --- |
| `googleTv` | Google TV and Android TV |
| `fireTv` | Amazon Fire TV |
| `mobile` | Android phone |
| `tablet` | Android tablet |

Use the APK's actual version name, including the variant suffix where present. Replace the checksum and byte count below with the values from the signed APK.

```json
{
  "apps": {
    "googleTv": {
      "versionCode": 5,
      "versionName": "0.1.4",
      "url": "https://github.com/AJtati/thatiflix-release/releases/download/android-v0.1.4/thatiflix-google-tv-0.1.4.apk",
      "sha256": "<SHA-256 of the signed APK>",
      "sizeBytes": 0,
      "notes": "Improved title details."
    }
  }
}
```

Apps check the [latest update manifest](https://github.com/AJtati/thatiflix-release/releases/latest/download/update.json). Keep any installer that the latest manifest still references.
