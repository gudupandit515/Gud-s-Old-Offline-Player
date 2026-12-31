# 🎵 Gud’s Old: Retro Offline Music Player for Android

An offline music player with an old-school turntable look. It plays the songs already on your phone and needs no internet.

| Songs | Player | Folders | Bass / EQ |
|---|---|---|---|
| ![Songs]<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/266ca26d-30c1-496d-85ef-988bdd895b4e" />
 | ![Player]<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/1735f70e-eb4c-4cdc-97b6-d99cb97b8a86" />
 | ![Folders]<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/6557ac03-8f13-48f9-9380-0f43a57923e8" />
 | ![Bass and EQ]<img width="720" height="1600" alt="image" src="https://github.com/user-attachments/assets/d134f643-5956-4176-8140-b5fa383a565f" />
 |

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
