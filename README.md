# 🎵 Gud’s Old: Retro Offline Music Player for Android

An offline music player with an old-school turntable look. It plays the songs already on your phone and needs no internet.

| Songs | Player | Folders | Bass / EQ |
|---|---|---|---|
| ![Songs](screenshots/1-songs.png) | ![Player](screenshots/2-player.png) | ![Folders](screenshots/3-folders.png) | ![Bass and EQ](screenshots/4-bass-eq.png) |

*Screenshots are browser previews of the app’s UI with sample data.*

## Features
- Spinning vinyl with the song’s embedded photo and a moving tonearm
- Radio-tuner style progress bar and 3D buttons
- Songs, folders, favourites, playlists and search
- Shuffle, repeat, sorting and sleep timer
- Bass Boost, DJ preset and 5-band equalizer
- Notification controls
- Opens audio files from your file manager
- Delete songs from the phone

## Install
Download the APK from the **Releases** page and open it on Android 6.0 or newer. Allow “Install unknown apps” if asked.

## Permissions
- **Music / storage:** to list, play and delete your songs.
- **Foreground service, wake lock, audio settings:** to keep playing in the background and apply sound effects.

The app does not request internet permission.

## Build from source (Ubuntu)
```sh
sh build.sh
```
The install command for the build tools is at the top of `build.sh`.

## Tech
Java (playback) and HTML, CSS and JavaScript in a WebView (interface).
