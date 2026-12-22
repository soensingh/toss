# Changelog

Notable changes to Toss are listed here. Toss is a website, so everyone gets each change on the date shown.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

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
