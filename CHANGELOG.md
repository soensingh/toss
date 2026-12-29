# Changelog

Notable changes to Toss are listed here. Toss is a website, so everyone gets each change on the date shown.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- **Scan a cloud instead of a QR code.** The sending screen now shows a soft, shimmering particle cloud with the code hidden inside it, like the cloud an iPhone shows to pair with another one. On the other device, choose **Receive → Scan the cloud** and point the camera at it: you're connected in about a second. The camera is used only on that screen, and the picture never leaves your device.
- **Prefer a QR code?** Tap **Show a QR code instead**: it's drawn as particles that fly into place and keep shimmering, and any camera app reads it.

### Fixed

- **Scanning the cloud on iPhones in dark mode.** The cloud used to glow on a dark card, which phone cameras handled badly: they brightened the picture for the dark screen and burnt the cloud out to white. The cloud now always sits on a soft white card (the rest of the page stays dark), and the scanner judges colour from that card, so it reads the same in a dark room as in daylight.

## 2026-12-29

### Added

- **Send to up to 8 devices with one code.** Everyone opens the same link or scans the same QR code; each device accepts for itself, and more can join while you share. Your screen lists every device with its progress, speed, time left and route.
- **Torrent-style sharing.** Files now go out as 4 MB pieces, and the receiving devices trade pieces with each other, rarest first, so your device doesn't have to send everything once per receiver. Pieces from another receiver are checked against the sender's fingerprint before they're used, and a device that sends a bad one is cut off.
- **Transfers now work across any networks.** When two devices can't reach each other directly (office Wi-Fi, strict firewalls, many mobile carriers), Toss switches them to its relay within about 5 seconds. Everything is encrypted on the device first, so the server can't read it, and nothing is stored.
- **A fresh look.** A new design throughout: sliding Send/Receive tabs, a big six-digit code, a live list of devices, a progress ring with speed and time left, and how much came from the other receivers.

### Changed

- **Faster finishes.** Control messages now have their own connection, which removes a slowdown that could hold up the last few seconds of a transfer.
- **Closed pages are noticed within seconds,** on both sides.

### Removed

- **The AirDrop / Quick Share button.** Toss now handles nearby devices itself, and devices that can't connect directly go through the relay.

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
