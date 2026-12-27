# Gabio downloads and setup

[Lire le guide en français](README.md)

Gabio is a movie and series player for computers, phones and tablets. Resume a video, track new episodes or watch with friends. Each person plays their own copy while the room keeps playback in sync.

> [!WARNING]
> **iOS 17 and iPadOS 17 users should wait.** The current Apple preview, 1.6.2 (build 17), can close as soon as it starts. Skip this installation or update on version 17. Earlier systems are unsupported. On newer systems, this preview remains experimental.

## Downloads

| Device | File to download | Guide |
| --- | --- | --- |
| Windows | [6.0.4 installer](https://github.com/GabGaabS/gabio-release/releases/download/v6.0.4/Gabio-Setup-6.0.4.exe) | [Windows](#install-on-windows) |
| Android 13 or later | [3.0.1 ARM64 APK](https://github.com/GabGaabS/gabio-release/releases/download/android-v3.0.1/Gabio-Android-3.0.1-arm64-v8a.apk) for most phones or [3.0.1 universal APK](https://github.com/GabGaabS/gabio-release/releases/download/android-v3.0.1/Gabio-Android-3.0.1-universal.apk) if unsure | [Android](#install-on-android) |
| Mac with macOS 13 or later | Preview 1.6.2 for [Apple silicon](https://github.com/GabGaabS/gabio-release/releases/download/apple-v1.6.2/Gabio-macOS-1.6.2-arm64.zip) or [Intel](https://github.com/GabGaabS/gabio-release/releases/download/apple-v1.6.2/Gabio-macOS-1.6.2-x64.zip) | [Mac](#install-on-mac) |
| iPhone or iPad | [Preview 1.6.2, build 17](#install-on-iphone-or-ipad) requires personal signing. **Skip on iOS or iPadOS 17.** | [AltStore Classic](#install-on-iphone-or-ipad) |

[Play your first video](#play-your-first-video) · [Pick up where you left off](#pick-up-where-you-left-off) · [Watch together](#watch-together) · [Troubleshooting](#troubleshooting) · [Report a problem](#report-a-problem)

Use the [Windows](https://github.com/GabGaabS/gabio-release/releases/tag/v6.0.4), [Android](https://github.com/GabGaabS/gabio-release/releases/tag/android-v3.0.1) or [Apple](https://github.com/GabGaabS/gabio-release/releases/tag/apple-v1.6.2) release page for notes and files. GitHub’s **Latest** label follows Windows. The application source code is private.

## Install on Windows

**Already using Gabio 6.0.3, 6.0.2, 6.0.1, 6.0.0 or 5.0.1?** Go to **Settings → Updates → Check for an update**. Download 6.0.4, then choose the option to install and restart. You can update directly from any of these versions.

If Gabio still says you are up to date, check again in a few minutes or run the installer over your current copy. Keep the existing installation to preserve your library and settings.

### First installation

1. Download **Gabio-Setup-6.0.4.exe** from the table above. Gabio uses the `.blockmap` and `latest.yml` files for automatic updates. You only need the EXE.
2. Close Gabio if it is running. Open the installer, follow the prompts and launch Gabio.

### If you see “Windows protected your PC”

<img src="https://wiki.unil.ch/ci/uploads/images/gallery/2025-07/smartscreen1.png" alt="French SmartScreen warning with More info highlighted" width="370">

*French example from the [University of Lausanne IT Centre](https://wiki.unil.ch/ci/uploads/images/gallery/2025-07/smartscreen1.png).*

1. **Read the warning.** If Windows detects malware, select **Don’t run**. Keep Microsoft Defender enabled.
2. For an unrecognized app, choose **More info** to check the file and publisher. The expected filename is **Gabio-Setup-6.0.4.exe**. The installer is unsigned, so Windows may show **Unknown publisher**.
3. Check that the installer came from the [official 6.0.4 release](https://github.com/GabGaabS/gabio-release/releases/tag/v6.0.4). Only choose **Run anyway** if available and you trust this file and accept the risk. If in doubt, cancel. If Windows blocks the app, respect that decision. [Microsoft’s SmartScreen guide](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation).

<details>
<summary>Check the downloaded file with PowerShell</summary>

In File Explorer, open the folder containing the installer. Right-click a blank area, choose **Open in Terminal**, and run this command in PowerShell.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Gabio-Setup-6.0.4.exe
```

The **Hash** column should match the value below for 6.0.4. Letter case does not matter. If the value differs, leave the file closed.

```text
B6DA882191E1F97FADF23190BB9DBDE528DCF8AF4DFA9945D2D63EEDFA34D4DF
```

</details>

## Install on Android

The table links to the stable **3.0.1** release. The optional [3.0.3 preview](https://github.com/GabGaabS/gabio-release/releases/tag/android-v3.0.3) adds filmographies and includes the security fixes from 3.0.2. It has been tested on an emulator. Testing on a physical phone is pending.

1. Check **Settings → About phone → Android version**. Gabio 3.0.1 (build 45) requires Android 13 or later.
2. Download one APK from the table. On most phones, choose **ARM64**. If your device is incompatible with that file, try the **universal APK**.
3. Open the APK from **Downloads**. If prompted, [allow this browser or file manager to install apps](https://support.google.com/pixelphone/answer/7391672?hl=en). Confirm **Install** or **Update**. You can turn that permission off afterwards.

The official APK is signed and distributed outside Google Play. Keep Play Protect enabled. If Android rejects the update, keep the exact message and filename. Avoid uninstalling or clearing app data. For later versions, check **Profile → Updates**.

### Android installation warnings

These Android 13 screenshots in French show two different paths. Your device may only display one of them.

<img src="assets/guide/android-installation-sources-inconnues.png" alt="Android settings for Chrome with Allow from this source switched off" width="235"> <img src="assets/guide/android-gabio-confirmation.png" alt="Android warning with Cancel and Continue after opening the Gabio APK from Files" width="235">

- **From your browser**. Check the browser name before granting permission. Afterwards you can revoke it under **Settings → Apps → Special app access → Install unknown apps**.
- **From Files**. The second example shows the warning when opening the official APK. Cancel if you did not initiate the download or a threat is detected. Keep Play Protect enabled.

## Start using Gabio

The examples below show the Windows interface shared by 5.0.1 and 6.0.1, and Android 3.0.1 with sample titles. The screenshots use French. To switch to English, open **Paramètres → Langue de l’interface** on Windows or Mac, **Profil → Langue de Gabio** on Android, or **Profile → App language** on iPhone and iPad. Audio and subtitle preferences are separate.

On a new Android installation, choose a display name for rooms. You can skip the addon and sync steps. To return to setup, use **Profile → Review initial setup**.

### Play your first video

1. Open **Discover** or search by title. Select a poster. For a series, choose a season and episode.
2. Choose a **source**, the specific copy that will play. A title can be listed even if no provider has a playable copy. If the list is empty, check **Addons** and enable a provider you trust. Use content you have permission to watch.
3. Start playback. Use the audio and subtitle menus to choose tracks. A subtitle marked **SDH** also describes sounds and speakers.

<img src="assets/guide/gabio-fiche.png" alt="Windows title page showing where to choose a source and invite a friend" width="800">

### Pick up where you left off

Select a poster under **Continue watching** to resume. Gabio can reuse the previous source if it is still cached. When you need a copy for a trip, choose the offline download option where available and check **Downloads** before leaving. Temporary playback cache can expire.

Open **Library → Followed series** to see announced dates and episode titles. The bell switches alerts on or off for that series. A broadcast date can appear before a source is available.

<img src="assets/guide/android-decouvrir.png" alt="Discover on Android with a selection of posters" width="300"> <img src="assets/guide/android-bibliotheque.png" alt="Android library with posters and viewing progress" width="300">

<img src="assets/guide/gabio-series.png" alt="Windows library with upcoming episodes and a bell for each series" width="800">

To continue on another device, use **Settings → Profile and synchronization** on Windows or **Profile → Sync** on Android. Enter the private pairing code only on your own devices. Sync can share your library and progress. Video files stay on the device where you saved them.

### Watch together

1. On Home or a title page, select the two-person icon labelled **Watch together**.
2. Select **Create a room**. Share the **room code** privately with your friend. Keep your device pairing and Sync codes to yourself.
3. Your friend selects **Watch together → Join with a code**. Each of you chooses a source for the same movie or episode. The room synchronizes playback controls. Each device plays its own copy.

<img src="assets/guide/gabio-ensemble.png" alt="Windows Watch together menu with separate options to create or join a room" width="800">

## Explore a filmography

In Windows 6.0.4 and Android 3.0.3, open a movie and select a name under **Director** or **Main cast**. You’ll see their films in that role, how many you’ve watched and your percentage. Hide watched films to see what’s left. Each film counts once.

The list covers released films on Wikidata with an IMDb ID. Credits may be incomplete. Gabio compares these titles with your watch history and Letterboxd imports on your device.

## Troubleshooting

| What happened | What to try |
| --- | --- |
| A title has no sources | Check that your addon is enabled and configured. Retry the search on the title page if a provider timed out. |
| A video is still loading | On Windows, select **Change source** while it opens. For a torrent, a peer must have the pieces you need. Try a different source if the first one stalls. |
| The picture freezes while audio continues | Note the playback time and whether seeking triggered it. Try a different source or a lower resolution. Check the last incident in **Diagnostics and reports**. |
| Cannot skip forward or back on Windows | Update to 6.0.4 and reopen the video. If you see `GAB_PLAY_TIMEOUT`, the start of the file is still unavailable. Retry or choose another source. |
| Subtitles stopped loading after a network interruption | On Android 3.0.1, keep the subtitle menu open when the connection returns or tap **Retry**. On Windows 6.0.4, restart the search from the subtitle menu. |
| A downloaded video stops offline | Check whether the download finished. A partially cached copy may need a connection for the next segment. |
| A friend is in the room but sees no video | Check that both devices selected the same episode and that each can open its own source. |

### Report a problem

On **Windows 6.0.4**, go to **Settings → Diagnostics and reports**. On **Android 3.0.1**, use **Profile → Diagnostics and reports**.

- To keep a local copy, use **Preview and save diagnostics** on Windows or **Save diagnostics** on Android. Review the file before sharing it. Detailed local logs may contain personal information.
- To contact the team, select **Report a problem**. Choose a category, describe what you did and include any error code. Leave out passwords, room codes, Sync codes, private addon links and personal details.
- Device details are optional and off by default. Select the checkbox only if you want to include them in this report. Choose **Prepare preview** and read the contents. To send, confirm your consent and press the send button. You can close the preview without sending anything.

The team receives submitted reports privately. Reports are scheduled for deletion after 30 days. Keep the receipt reference if you need to follow up.

## Install on Mac

The [1.6.2 preview](https://github.com/GabGaabS/gabio-release/releases/tag/apple-v1.6.2) requires macOS 13 or later. It is locally signed and has no Apple notarization. This build has not been run on a Mac for validation.

1. Open **Apple menu → About This Mac**. If you see **Chip** followed by Apple M1, M2 or another Apple chip, choose [Apple silicon](https://github.com/GabGaabS/gabio-release/releases/download/apple-v1.6.2/Gabio-macOS-1.6.2-arm64.zip). If **Processor** lists Intel, choose [Intel](https://github.com/GabGaabS/gabio-release/releases/download/apple-v1.6.2/Gabio-macOS-1.6.2-x64.zip). [Apple’s identification guide](https://support.apple.com/en-us/116943) shows where to look.
2. Open the ZIP in **Finder → Downloads**. Drag **Gabio.app** into **Applications**. For updates, quit Gabio first and replace the app. Keep the data folders.
3. Open **Applications → Gabio**. Check **Settings → Updates** for later versions.

If macOS cannot verify the developer, check where the ZIP came from and compare its [SHA-256 checksum](https://github.com/GabGaabS/gabio-release/releases/download/apple-v1.6.2/SHA256SUMS-Apple.txt). Read [Apple’s guidance for opening downloaded apps](https://support.apple.com/en-us/102445). If macOS says the app is damaged or may harm your computer, stop and keep Mac security protections enabled.

<details>
<summary>Compare the two macOS alerts</summary>

**Unable to verify the app.** Check the download source and your Mac model before deciding whether to proceed.

<img src="https://cdsassets.apple.com/live/7WUAS350/images/macos/sequoia/macos-sequoia-app-not-opened-could-not-verify-free-from-malware.png" alt="macOS cannot verify the app" width="310">

**Malware blocked.** Stop installation and leave the file in the Trash.

<img src="https://cdsassets.apple.com/live/7WUAS350/images/macos/sequoia/macos-sequoia-malware-blocked-and-moved-to-trash-app-not-opened-contains-malware-send-to-apple.png" alt="macOS blocked malware and moved the app to the Trash" width="310">

[Apple Support examples](https://support.apple.com/en-us/102445) use a placeholder app name.

</details>

## Install on iPhone or iPad

> [!WARNING]
> **Do not install or update to 1.6.2 on iOS 17 or iPadOS 17.** The app can quit at launch. Renewing the signature will not fix this issue. Older systems are unsupported. This preview has not been validated on a physical iPhone or iPad.

On newer systems, the preview requires personal signing. You need a computer, a USB cable and your Apple Account. AltStore Classic can sign the unsigned IPA using AltServer.

1. Follow the AltStore Classic instructions for [Windows](https://faq.altstore.io/altstore-classic/how-to-install-altstore-windows) or [Mac](https://faq.altstore.io/altstore-classic/how-to-install-altstore-macos). Start **AltServer**, connect the unlocked device by USB and confirm that you trust your computer.
2. From the AltServer menu, choose **Install AltStore**, then your device. Keep Apple credentials out of Gabio, GitHub and support messages.
3. In **Settings → General → VPN & Device Management**, trust only your own profile. AltStore requires [Developer Mode](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device), which reduces some device protections. If you accept this, enable it in **Settings → Privacy & Security**, restart and confirm.
4. Open this page in Safari and [add Gabio to AltStore Classic](https://altstore.io/source/raw.githubusercontent.com/GabGaabS/gabio-release/main/altstore/gabio.json?app=io.gabio.apple). Confirm and install Gabio. If the link fails, download the [unsigned IPA for iPhone and iPad](https://github.com/GabGaabS/gabio-release/releases/download/apple-v1.6.2/Gabio-iOS-1.6.2-unsigned.ipa) to **Files**. In **AltStore → My Apps**, tap **+** and select that file.

With a free Apple Account, [the profile expires after seven days](https://developer.apple.com/support/compare-memberships/). Before then, open [AltStore → My Apps → Refresh All](https://faq.altstore.io/altstore-classic/your-altstore). For updates, use the same account and install over Gabio. If AltStore cannot find AltServer, keep your computer awake and AltServer open, then reconnect by USB or check that Wi-Fi sync is enabled on the same network. [AltStore troubleshooting](https://faq.altstore.io/altstore-classic/troubleshooting-guide)

<details>
<summary>Recognize the “Developer Mode Required” alert on iPhone or iPad</summary>

<img src="https://f000.backblazeb2.com/file/help-testappio/2023/01/ios-16-developer-mode-0.png" alt="Example iPhone Developer Mode Required alert" width="240">

This [TestApp.io example](https://help.testapp.io/faq/enable-developer-mode-ios/) shows a sample app. If you see this alert for your personal installation, return to step 3. You can skip the installation if you prefer to keep Developer Mode off. Enabling it does not fix the launch issue on iOS 17.

</details>

### Background transfers

iOS and iPadOS can suspend a transfer when you leave Gabio or lock the screen. Check that the download finished before travelling.
