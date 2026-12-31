# 🎵 Gud’s Old: Retro Offline Music Player for Android

An offline music player with an old-school turntable look. It plays the songs already on your phone and needs no internet.

| Songs | Player | Folders | Bass / EQ |
|---|---|---|---|
<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/63a582bc-d41b-4d79-b5f2-d5cfac86276c" /> <img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/93bfad7c-31a9-419b-84d0-2a6cd8f2b4d6" /> <img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/6d857c8d-1c5f-4357-8497-891fbb216cab" /> <img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/578833ee-f9f8-4bab-9f1a-315dd18d20ab" />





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
