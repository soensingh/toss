# Changelog

Notable changes to Toss are listed here. Toss is a website, so everyone gets each change on the date shown.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## 2026-12-23

### Added

- **Up to 3.5× faster on Wi-Fi.** Transfers now run over six parallel connections, in 4 MB blocks. A single connection slows down every time Wi-Fi drops a packet; six together use nearly the whole link. With an older version on the other side, Toss falls back to one connection.

- **A map of the route your files take.** Your device → (router, internet or relay, if any) → the other device, by name, with the ping. It says **Local network** when the files go straight across your Wi-Fi (the fastest route, and they never leave it), **Direct · internet** when they cross the internet, or **Relayed** when a relay carries them, and shows that the Toss server only introduced the two devices. On a slow route, a short tip explains why and how to get the fast one.
- **Device names.** Each device is named from its browser ("Mac", "iPhone", or the Android phone's model) and can be renamed. Names go device to device, never through the server.
- **Time taken.** When a transfer finishes, both sides see how long it took and the average speed, for the whole transfer and for each file.
- **AirDrop, Quick Share and Nearby sharing.** On Apple, Android and Windows devices, the sending screen offers your device's own nearby sharing for the picked files, for when the other device is right next to you.

### Changed

- **Better advice when devices can't connect on the same network.** If both devices are on one network that keeps them apart (common on office and guest Wi-Fi), Toss now says so and suggests a home Wi-Fi or a phone's hotspot.

## 2026-12-22

The first public version, at [tossit.soensingh.com](https://tossit.soensingh.com).

### Added

- **Direct, encrypted transfers** between two browsers over WebRTC. Files are never uploaded; the server only introduces the two devices.
- **Three ways to pair:** a link, a QR code, or a 6-digit code that expires after 30 minutes if no one uses it.
- **Accept or Decline:** the receiver sees every file name and size first, and nothing downloads until they accept.
- **Live progress** for each file, with speed and time left, and a badge showing whether the connection is direct or relayed.
- **Up to 200 files per transfer,** dropped anywhere on the page or picked from a file chooser. A single file saves by itself; several get **Save all**.
- **Clear messages when something goes wrong:** the other person leaving, a declined or cancelled transfer, an expired code, or networks that block direct connections.
- **Phone-friendly:** large buttons, a number keypad for the code, the share sheet for the link, and the screen kept on during a transfer where the browser allows it.
- **Light and dark** appearance, following the device's setting.
- **Privacy by design:** no accounts, cookies, analytics or external fonts; file names shown only as plain text; a strict Content Security Policy.
