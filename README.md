# Mixtape

Your own music player for Windows and Android. Add your own songs, play them with no internet, and keep your PC and phone in sync over your home Wi-Fi.

## Download

**[Get the latest version](https://github.com/goldenleggings/Mixtape/releases/latest)**

| For | File |
| --- | --- |
| Windows PC (64-bit) | `Mixtape-Setup-….exe` |
| Android phone (Android 7 or newer) | `Mixtape-Android-….apk` |

You can use either one alone, or both together.

## What it does

- Plays your own music files (MP3, M4A, WAV, OGG, FLAC and more). It starts empty and comes with no songs.
- Playlists, tags, favorites, and a library you can browse by song, artist, album or tag
- Finds each song's tempo and key, and can build playlists from them
- Shuffle that can lean toward similar or different songs, with weights if you want them
- Sleep timer, crossfade, themes and more
- Friends (optional): send songs, listen along, and share channels
- Fusion Lab (Windows): split songs into drums, bass, vocals and other parts, and combine them into something new

## Install on Windows

1. Download the `.exe`. If your browser holds it back, see [below](#if-the-download-gets-stuck-in-chrome).
2. Open it. Windows may say **"Windows protected your PC"**. That appears because the app isn't signed by a registered publisher. If you're happy to continue, click **More info**, then **Run anyway**.
3. If you want to sync with a phone, let Mixtape through the firewall on **Private networks** when Windows asks.

### If the download gets stuck in Chrome

If the file is named something like `Unconfirmed 123456.crdownload`, Chrome is either still downloading it or waiting for you to confirm it. Chrome does this with apps that few people have downloaded and that aren't signed by a registered publisher.

1. Press **Ctrl+J** to open Chrome's Downloads page.
2. Find the Mixtape file. If it has a warning, such as "isn't commonly downloaded" or "Suspicious download", choose **Keep** or **Download suspicious file**. This may be behind an arrow or the **⋮** menu, and the wording varies by version.
3. Once the file has its proper name, open it.

Don't rename the `.crdownload` file yourself. Only keep the file if you downloaded it from this page. Edge may show a similar warning, with **Keep** in its **⋯** menu.

## Install on Android

1. Download the `.apk` on your phone and open it.
2. If asked, allow **Install unknown apps** for the app you opened it with, then tap **Install**.
3. Allow notifications. They show the play controls and keep music playing with the screen off.

## Sync your phone and PC

1. On the PC, open **Settings → Account & sync** and create an account. The account lives only on your PC.
2. On the phone, on the same Wi-Fi, open the same settings, choose **Find my PC**, and sign in.

Your phone syncs whenever it's home and Mixtape is running on the PC. Away from home, it plays everything saved on it.

## Updating

Download the newer version and install it over the old one. Your songs stay.

## Privacy

Your library stays on your own devices, and syncing stays on your home network. The optional Friends features are different: they use the internet. Devices find each other through public relay servers, then connect directly with end-to-end encryption.

## Credits

Mixtape includes these open-source parts:

- [HTDemucs](https://github.com/facebookresearch/demucs) by Meta Platforms, MIT License (ONNX version © 2026 Ghilda, MIT License)
- [ONNX Runtime Web](https://github.com/microsoft/onnxruntime) by Microsoft, MIT License
- [Trystero](https://github.com/dmotz/trystero) by Dan Motzenbecker, MIT License
- [jsmediatags](https://github.com/aadsm/jsmediatags), [Electron](https://www.electronjs.org) and [Capacitor](https://capacitorjs.com)
- Fonts: Bricolage Grotesque, Figtree and JetBrains Mono
