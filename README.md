# BOZISM for Android (beta)

A music player for Android. YouTube, your Spotify playlists and your own music files in one place, and it keeps playing with the screen off.

**[Download the latest version](https://github.com/bozker/BOZISM-Android/releases/latest)** (about 40 MB). On a computer? See [BOZISM for Windows, macOS and Linux](https://github.com/bozker/BOZISM).

<table>
  <tr>
    <td width="25%"><img src="screenshots/player.png" alt="The player"></td>
    <td width="25%"><img src="screenshots/playlist.png" alt="A playlist"></td>
    <td width="25%"><img src="screenshots/sound.png" alt="Even volume, equaliser and crossfade"></td>
    <td width="25%"><img src="screenshots/light.png" alt="Playlists in folders, light theme"></td>
  </tr>
</table>

## This is a beta

BOZISM for Android has only been tested on an emulator (a pretend phone) with Android 16, **not on a real phone yet**. Expect some bugs, and please [report them](#something-not-working). Not tried yet:

- Android 8 to 15 (it's made to install on Android 8 and newer)
- Bluetooth headphones and cars, and battery use over many hours
- Samsung, Xiaomi and other phones that close apps in the background to save battery
- Playing with no internet, adding a folder or font of your own choice, importing from Spotify, and signing in to Spotify or Last.fm

## What it does

- **Keeps playing** in other apps and with the screen off, with controls on the lock screen
- **Any speed**, with or without keeping the pitch, and **tuning** (432 Hz and more)
- **Even volume**, an **equaliser**, **gapless** playback and **crossfade**
- **Synced lyrics**, playlists in folders, smart playlists and stats
- **Your own music**: the songs in your phone's Music and Download folders show up by themselves
- **Make it yours**: picture and gradient themes, and fonts
- **Move your library** to or from BOZISM on a computer, over Wi-Fi or as a file

## Install

You need Android 8 or newer.

1. On your phone, download `BOZISM-Android-<version>.apk` from the [latest release](https://github.com/bozker/BOZISM-Android/releases/latest) and open it.
2. Android asks whether your browser may install apps: choose **Settings**, allow it, and go back.
3. Tap **Install**. Google Play Protect may warn that it doesn't know the app, since BOZISM isn't on the Play Store.

BOZISM looks for new versions when it opens and once a day; when there is one, a red dot appears on its logo. The first update asks you to allow BOZISM to install apps. BOZISM closes while it updates, so open it again afterwards.

### Google's new rules for apps from outside the Play Store

During 2027 Google is starting to require that apps come from developers who have registered with it, on most Android phones. BOZISM isn't registered. Where the rules apply, you can still install and update it after switching on Android's "advanced flow" once, which includes a one-day wait. [Google explains it here](https://developer.android.com/developer-verification/guides/faq).

### If the music stops with the screen off

Some phones close apps to save battery. In your phone's settings, open **Apps > BOZISM > Battery** and choose **Unrestricted** (the name differs between phones).

## Privacy

Your library stays on your phone. BOZISM collects nothing and has no account. It connects to YouTube (to play music), LRCLIB (lyrics), GitHub (to check for a new version), and Spotify or Last.fm only if you connect them yourself. If you copy your library to a computer over Wi-Fi, it goes straight from one to the other, only while you have that open; it isn't encrypted, so do it on a network you trust.

## Something not working?

In BOZISM open **More > Report a problem**: it copies a short report and opens the **[report form](https://github.com/bozker/BOZISM-Android/issues/new?template=problem.yml)**, where you paste it. Reports are public, and need a free GitHub account.

## Uninstall

Uninstall it like any other app. **This also deletes your BOZISM library** (playlists, likes, stats). To keep it, first use **More > Import > Save as a file**. Your music files stay.

## About

BOZISM is an unofficial, independent project. It isn't made by, endorsed by or affiliated with YouTube, Google, Spotify or Last.fm. This repository only hosts the downloads.