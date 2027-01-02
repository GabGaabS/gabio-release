# Install Gabio on Windows, Android, Mac, iPhone or iPad

[About Gabio](README.en.md) · [Guide en français](GUIDE.md)

> [!WARNING]
> **iOS 17 and iPadOS 17 users should wait.** The current Apple preview, 1.6.2 (build 17), can close as soon as it starts. Skip this installation or update on version 17. Earlier systems are unsupported. On newer systems, this preview remains experimental.

## Downloads

| Device | File to download | Guide |
| --- | --- | --- |
| Windows | [6.3.0 installer](https://github.com/GabGaabS/gabio-release/releases/download/v6.3.0/Gabio-Setup-6.3.0.exe) | [Windows](#install-on-windows) |
| Android 13 or later | [3.0.1 ARM64 APK](https://github.com/GabGaabS/gabio-release/releases/download/android-v3.0.1/Gabio-Android-3.0.1-arm64-v8a.apk) for most phones or [3.0.1 universal APK](https://github.com/GabGaabS/gabio-release/releases/download/android-v3.0.1/Gabio-Android-3.0.1-universal.apk) if unsure | [Android](#install-on-android) |
| Mac with macOS 13 or later | Preview 1.6.2 for [Apple silicon](https://github.com/GabGaabS/gabio-release/releases/download/apple-v1.6.2/Gabio-macOS-1.6.2-arm64.zip) or [Intel](https://github.com/GabGaabS/gabio-release/releases/download/apple-v1.6.2/Gabio-macOS-1.6.2-x64.zip) | [Mac](#install-on-mac) |
| iPhone or iPad | [Preview 1.6.2, build 17](#install-on-iphone-or-ipad) requires personal signing. **Skip on iOS or iPadOS 17.** | [AltStore Classic](#install-on-iphone-or-ipad) |

[Play your first video](#play-your-first-video) · [Pick up where you left off](#pick-up-where-you-left-off) · [Watch together](#watch-together) · [Troubleshooting](#troubleshooting) · [Report a problem](#report-a-problem)

Use the [Windows](https://github.com/GabGaabS/gabio-release/releases/tag/v6.3.0), [Android](https://github.com/GabGaabS/gabio-release/releases/tag/android-v3.0.1) or [Apple](https://github.com/GabGaabS/gabio-release/releases/tag/apple-v1.6.2) release page for notes and files. GitHub’s **Latest** label follows Windows. The application source code is private.

## Install on Windows

Finish playback or leave your room, then go to **Settings → Updates → Check for an update**. On 6.2.0, select **Install and restart** to update to 6.3.0. Older versions may ask you to select **Download 6.3.0** first.

If Gabio still says you are up to date, check again in a few minutes or run the installer over your current copy. Keep the existing installation to preserve your library and settings.

### First installation

1. Download [Gabio-Setup-6.3.0.exe](https://github.com/GabGaabS/gabio-release/releases/download/v6.3.0/Gabio-Setup-6.3.0.exe). Gabio uses the `.blockmap` and `latest.yml` files for automatic updates. You only need the EXE.
2. Close Gabio if it is running. Open the installer, follow the prompts and launch Gabio.

### If you see “Windows protected your PC”

<img loading="lazy" decoding="async" src="https://wiki.unil.ch/ci/uploads/images/gallery/2025-07/smartscreen1.png" alt="French SmartScreen warning with More info highlighted" width="370">

*French example from the [University of Lausanne IT Centre](https://wiki.unil.ch/ci/uploads/images/gallery/2025-07/smartscreen1.png).*

1. **Read the warning.** If Windows detects malware, select **Don’t run**. Keep Microsoft Defender enabled.
2. For an unrecognized app, choose **More info** to check the file and publisher. The expected filename is **Gabio-Setup-6.3.0.exe**. The installer is unsigned, so Windows may show **Unknown publisher**.
3. Check that the installer came from the [official 6.3.0 release](https://github.com/GabGaabS/gabio-release/releases/tag/v6.3.0). Only choose **Run anyway** if available and you trust this file and accept the risk. If in doubt, cancel. If Windows blocks the app, respect that decision. [Microsoft’s SmartScreen guide](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation).

<details>
<summary>Check the downloaded file with PowerShell</summary>

In File Explorer, open the folder containing the installer. Right-click a blank area, choose **Open in Terminal**, and run this command in PowerShell.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Gabio-Setup-6.3.0.exe
```

The **Hash** column should match the value below for 6.3.0. Letter case does not matter. If the value differs, leave the file closed.

```text
C4E07A7772C553EC6E99A86FC857EEC6566909925C28428D2367EEDDA8E718EA
```

</details>

## Install on Android

The steps below install the stable **3.0.1** release. To try the new [Friends](#invite-a-friend) screen, choose the ARM64 APK on the [optional 3.3.0 preview page (build 50)](https://github.com/GabGaabS/gabio-release/releases/tag/android-v3.3.0) instead. It includes the security fixes from 3.0.2.

1. Check **Settings → About phone → Android version**. Gabio 3.0.1 (build 45) requires Android 13 or later.
2. On most phones, download the [ARM64 APK](https://github.com/GabGaabS/gabio-release/releases/download/android-v3.0.1/Gabio-Android-3.0.1-arm64-v8a.apk). If your device is incompatible with that file, try the [universal APK](https://github.com/GabGaabS/gabio-release/releases/download/android-v3.0.1/Gabio-Android-3.0.1-universal.apk).
3. Open the APK from **Downloads**. If prompted, [allow this browser or file manager to install apps](https://support.google.com/pixelphone/answer/7391672?hl=en). Confirm **Install** or **Update**. You can turn that permission off afterwards.

The official APK is signed and distributed outside Google Play. Keep Play Protect enabled. If Android rejects the update, keep the exact message and filename. Avoid uninstalling or clearing app data. For later versions, check **Profile → Updates**.

If you’re already on the **3.2.0 preview**, open **Profile → Updates** and tap **Install** to update to 3.3.0. If prompted, allow Gabio to install apps, then confirm the update in Android.

### Android installation warnings

These Android 13 screenshots in French show two different paths. Your device may only display one of them.

<img loading="lazy" decoding="async" src="assets/guide/android-installation-sources-inconnues.png" alt="Android settings for Chrome with Allow from this source switched off" width="235"> <img loading="lazy" decoding="async" src="assets/guide/android-gabio-confirmation.png" alt="Android warning with Cancel and Continue after opening the Gabio APK from Files" width="235">

- **From your browser**. Check the browser name before granting permission. Afterwards you can revoke it under **Settings → Apps → Special app access → Install unknown apps**.
- **From Files**. The second example shows the warning when opening the official APK. Cancel if you did not initiate the download or a threat is detected. Keep Play Protect enabled.

## Start using Gabio

Screenshots show the French interface with demo data. Menus vary by device. To switch to English, open **Paramètres → Langue de l’interface** on Windows or Mac, **Profil → Langue de Gabio** on Android, or **Profile → App language** on iPhone and iPad. Audio and subtitle preferences are separate.

On a new Android installation, choose a display name for rooms. You can skip the addon and sync steps. To return to setup, use **Profile → Review initial setup**.

### Play your first video

Gabio plays personal files and videos from your sources. It doesn’t supply movies. Availability depends on your compatible Stremio addons. [Other peers can see your IP address when you use torrents](https://www.bittorrent.com/en/support/solutions/articles/29000051981-can-other-users-see-my-ip-address-while-downloading-or-seeding-/).

1. Open **Discover** or search by title. Select a poster. For a series, choose a season and episode.
2. Choose a **source**, the specific copy that will play. A title can be listed even if no provider has a playable copy. If the list is empty, check **Addons** and enable a provider you trust. Use content you have permission to watch.
3. Start playback. Use the audio and subtitle menus to choose tracks. A subtitle marked **SDH** also describes sounds and speakers. Adjust the subtitle delay if the text appears too early or too late. You can also adjust the playback speed.

On Windows, select **Choose a local file** to open a video from your PC. You can also filter sources by language or quality. Check the actual audio tracks in the player, as they can differ from the listing.

<img loading="lazy" decoding="async" src="assets/guide/gabio-fiche.png" alt="Windows title page showing where to choose a source and invite a friend" width="800">

### Pick up where you left off

Select a poster under **Continue watching** to resume. Gabio can reuse the previous source if it is still cached. Before a trip, download episodes in advance and check that the transfer has finished. Temporary playback cache can expire. On Android you can also free up space automatically after you finish an episode.

Open **Library → Followed series** to see announced dates and episode titles. The bell switches alerts on or off for that series. A broadcast date can appear before a source is available.

<img loading="lazy" decoding="async" src="assets/guide/android-decouvrir.png" alt="Discover on Android with a selection of posters" width="300"> <img loading="lazy" decoding="async" src="assets/guide/android-bibliotheque.png" alt="Android library with posters and viewing progress" width="300">

<img loading="lazy" decoding="async" src="assets/guide/gabio-series.png" alt="Windows library with upcoming episodes and a bell for each series" width="800">

To continue on another device, use **Settings → Profile and synchronization** on Windows or **Profile → Sync** on Android. Enter the private pairing code only on your own devices. Sync can share your library and progress. Video files stay on the device where you saved them.

### Ratings and stats

On Windows, open **Settings** and find **Letterboxd**. Connect your account to sync your ratings and viewing history, or import `ratings.csv` from your export for ratings only. To rate a movie in Gabio, open its page, select your rating and save it. You can keep local ratings and view your monthly or yearly stats.

### Remote control and TV

Create a room on your PC. Open **Remote** on your Android phone and enter the room code. You can pause or skip ahead without loading a second copy of the video.

To cast from Windows, connect your PC and compatible TV to the same local network. In the player’s cast menu, choose the TV. Select your computer again to switch back. Support depends on the video format and the TV.

### Watch together

1. On Home or a title page, select the two-person icon labelled **Watch together**.
2. Select **Create a room**. Share the **room code** privately with your friend. Keep your device pairing and Sync codes to yourself.
3. Your friend selects **Watch together → Join with a code**. Each of you chooses a source for the same movie or episode. The room synchronizes playback controls. Each device plays its own copy.

<img loading="lazy" decoding="async" src="assets/guide/gabio-ensemble.png" alt="Windows Watch together menu with separate options to create or join a room" width="800">

### Invite a friend

On **Windows 6.3.0** and the **Android 3.3.0 preview**, you can invite someone without sending a room code every time.

1. Open **Friends** and enable invitations if prompted. Select **Add** (or **+** on small screens), copy **My friend code** and share it privately with your friend.
2. Your friend opens **Friends → Add**, pastes your code and selects **Send request**. Open **Requests → Received** and select **Accept**. Requests you send appear under **Sent**.
3. Search for your friend by name. You can leave out accents. Open **⋯** next to their name and select **Add to favourites** (**Add to favorites** on Android) to keep them at the top of the list on this device.
4. Select **Invite**. If you have no room yet, select **Create and invite**. In an existing room, only the host can invite people.

Your friend has **15 minutes** to open **Friends** and select **Join** at the top of the list. On Android, keep Gabio in the foreground to receive invitations.

## Explore a filmography

Select **People** in the Windows 6.3.0 search bar or under **Discover** in the Android 3.3.0 preview. Type a name, then submit. Look at the example film and birth year, when available, to tell people with the same name apart.

<img loading="lazy" decoding="async" src="assets/guide/gabio-personnes.png" width="1281" alt="Windows search for Nolan with four results showing a film and birth year for each person">

Choose directing or acting credits. You can also select a name under **Director** or **Main cast** on a movie page. Each role has its own percentage. Hide watched films to see what’s left. Each film counts once.

In **People** mode, Gabio sends the search to Wikidata. Choose this mode before you type to keep the name out of regular title searches.

The list covers released films on Wikidata with an IMDb ID. Credits may be incomplete. Gabio compares these titles with your watch history and Letterboxd imports on your device.

## Troubleshooting

| What happened | What to try |
| --- | --- |
| A title has no sources | Check that your addon is enabled and configured. Retry the search on the title page if a provider timed out. |
| Torrent metadata timed out | Gabio could not get a file list in time. Retry or switch sources. |
| A video is still loading | On Windows, select **Change source** while it opens. For a torrent, a peer must have the pieces you need. Try a different source if the first one stalls. |
| The picture freezes while audio continues | Note the playback time and whether seeking triggered it. Try a different source or a lower resolution. Check the last incident in **Diagnostics and reports**. |
| Cannot skip forward or back on Windows | Update to 6.3.0 and reopen the video. If you see `GAB_PLAY_TIMEOUT`, the start of the file is still unavailable. Retry or choose another source. |
| Subtitles stopped loading after a network interruption | On Android 3.0.1, keep the subtitle menu open when the connection returns or tap **Retry**. On Windows 6.3.0, restart the search from the subtitle menu. |
| A downloaded video stops offline | Check whether the download finished. A partially cached copy may need a connection for the next segment. |
| My friend can’t see the invitation | Check that the friend request was accepted. Keep Gabio open and look at the top of the Friends list. After 15 minutes, the host can send another invitation. |
| A friend is in the room but sees no video | Check that both devices selected the same episode and that each can open its own source. |
| No report confirmation | Save your diagnostics locally, note the error code and check your connection before retrying. |

### Report a problem

On **Windows 6.3.0**, go to **Settings → Diagnostics and reports**. On **Android 3.0.1**, use **Profile → Diagnostics and reports**.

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

<img loading="lazy" decoding="async" src="https://cdsassets.apple.com/live/7WUAS350/images/macos/sequoia/macos-sequoia-app-not-opened-could-not-verify-free-from-malware.png" alt="macOS cannot verify the app" width="310">

**Malware blocked.** Stop installation and leave the file in the Trash.

<img loading="lazy" decoding="async" src="https://cdsassets.apple.com/live/7WUAS350/images/macos/sequoia/macos-sequoia-malware-blocked-and-moved-to-trash-app-not-opened-contains-malware-send-to-apple.png" alt="macOS blocked malware and moved the app to the Trash" width="310">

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

<img loading="lazy" decoding="async" src="https://f000.backblazeb2.com/file/help-testappio/2023/01/ios-16-developer-mode-0.png" alt="Example iPhone Developer Mode Required alert" width="240">

This [TestApp.io example](https://help.testapp.io/faq/enable-developer-mode-ios/) shows a sample app. If you see this alert for your personal installation, return to step 3. You can skip the installation if you prefer to keep Developer Mode off. Enabling it does not fix the launch issue on iOS 17.

</details>

### Background transfers

iOS and iPadOS can suspend a transfer when you leave Gabio or lock the screen. Check that the download finished before travelling.
