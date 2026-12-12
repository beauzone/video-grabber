# Video Grabber — Downloads & Updates

This repository hosts the **release downloads and the auto-update feed** for Video Grabber, a macOS app and browser extension (Chrome, Firefox, Safari) for downloading videos and transcripts with yt-dlp and ffmpeg.

Video Grabber is a closed-source product. Its source code is not published here or anywhere else; this repository exists so installed copies can check for updates and so you can download the current version.

## Download

Grab the latest build from the [Releases page](https://github.com/beauzone/video-grabber/releases/latest):

| File | What it is |
| --- | --- |
| `Video-Grabber-vX.Y.Z.dmg` | The macOS app (signed and notarized). Drag it into Applications. |
| `Video-Grabber-Installer-vX.Y.Z.dmg` | Legacy one-click installer for the Chrome native helper. |
| `video-grabber-extension-vX.Y.Z-cws.zip` | Chrome / Chromium / Brave / Edge extension package. |
| `video-grabber-extension-vX.Y.Z-firefox.zip` | Firefox extension package. |
| `video-grabber-extension-vX.Y.Z-safari.zip` | Safari web extension resources (the Safari extension is also bundled inside the app). |
| `videograbberd` | Team Hub daemon for shared-server deployments. |
| `appcast.xml`, `*-sparkle.zip` | Auto-update feed and archive used by the app. You never need to download these by hand. |

## Requirements

- macOS 14 or later (Apple silicon or Intel)
- For the browser extension: Chrome 127+, a Chromium-based browser, Firefox, or Safari 17+
- `yt-dlp` and `ffmpeg` are downloaded by the app on first run, or installed with Homebrew (`brew install yt-dlp ffmpeg`)

## Updates

The app checks this repository's release feed and offers updates in-app. Browser extensions installed from a store update through the store; side-loaded extensions poll this repository's latest release.

## Support

Issues are not enabled on this repository. Support for the released builds is handled through Video Grabber's own channels.
