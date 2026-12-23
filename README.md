<div align="center">

<img src="assets/icon.png" width="112" height="112" alt="Toss icon: a white arrow arcing across a purple square">

# Toss

**Send files directly. Nothing stored.**

Toss moves files from one browser to another over a direct, encrypted connection.<br>
No account, no app to install, and your files are never uploaded anywhere.

[![Open Toss](https://img.shields.io/badge/Open-tossit.soensingh.com-5b5cf0)](https://tossit.soensingh.com)
[![No sign-up](https://img.shields.io/badge/Sign--up-none-8b5cf6)](#privacy-and-security)
[![Files never uploaded](https://img.shields.io/badge/Files-never%20uploaded-1f9d55)](#how-it-works)
[![License: Proprietary](https://img.shields.io/badge/License-Proprietary-555555)](LICENSE)

[Open Toss](https://tossit.soensingh.com) ·
[How it works](docs/HOW-IT-WORKS.md) ·
[Changelog](CHANGELOG.md) ·
[Report a bug](https://github.com/soensingh/toss/issues/new/choose) ·
[Discussions](https://github.com/soensingh/toss/discussions)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <img src="assets/hero.png" width="100%" alt="On a laptop, Toss shows a QR code, a 6-digit code and a link. On a phone next to it, the files are arriving: Itinerary.pdf is done, Holiday video.mp4 is part-way through at about 21 MB/s. A route map above the files shows Mac → Android phone over the local network, and notes that the Toss server only introduced the two devices.">
</picture>

</div>

## What it does

Pick files on one device and open a link on the other. The files travel straight between the two browsers.

- **Device to device.** Laptop to phone, phone to laptop, or between two computers. Files take the most direct path the network allows, often without leaving your Wi-Fi.
- **Six lanes at once.** Big files are split into blocks and sent over six parallel connections. On Wi-Fi, where a single connection slows down every time a packet goes missing, that's 2–3.5× faster in our tests.
- **Nothing to sign up for or install.** It's a web page. Open it, send, close it.
- **Three ways to pair.** Scan a QR code, open a link, or type a 6-digit code.
- **You decide what arrives.** The receiver sees every file name and size first, and nothing downloads until they press **Accept**.
- **Live progress, then the time it took.** A bar for each file with percentage, speed and time left. When it's done, both sides see how long it took and the average speed.
- **Knows the fastest way, and shows it.** When both devices are on the same Wi-Fi, the files go straight across it and never leave it. A small route map shows exactly where they go: your device → (router, internet or relay, if any) → the other device, by name, with the ping, and the Toss server marked as not carrying any of it. Rename your device to tell them apart.
- **AirDrop and Quick Share too.** On Apple, Android and Windows devices, one tap hands the files to your device's own nearby sharing when the other device is right next to you.
- **Many files at once.** Up to 200 per transfer. Drop them anywhere on the page.
- **Made for phones too.** Large buttons, a number keypad for the code, the share sheet for the link, and the screen stays on during a transfer where the browser allows it.
- **Light and dark,** following your device's setting.

## How to use it

**To send:**
1. Open [tossit.soensingh.com](https://tossit.soensingh.com) and drop files on the page, or tap to choose them.
2. Share the link, let the other person scan the QR code, or read them the 6-digit code.
3. Keep the page open until it says **Sent!**

**To receive:**
1. Open the link, or scan the QR code. Or go to [tossit.soensingh.com](https://tossit.soensingh.com), choose **Receive** and type the code.
2. Check the file names and sizes, then press **Accept**.
3. Save the files. A single file saves by itself; for several, use **Save all**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/send-steps-dark.png">
  <img src="assets/send-steps.png" width="100%" alt="Sending in three steps: drop or choose files; share the link, QR code or 6-digit code; then Sent!, with the time taken, the average speed and a Local network badge.">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/receive-steps-dark.png">
  <img src="assets/receive-steps.png" width="100%" alt="Receiving on a phone in four steps: type the code or scan; check the three incoming files, then Accept; the files arrive over the local network, with a route map from the Mac to this phone and live progress; then the files are received, with the time taken, and Save for each file or Save all.">
</picture>

## How it works

```mermaid
flowchart LR
    A["Sender's browser"] -- "① pairing and connection setup<br/>(small messages, no file data)" --> S(("Toss server"))
    S -- "①" --> B["Receiver's browser"]
    A == "② the files, encrypted end to end<br/>(WebRTC, device to device)" ==> B
```

1. **Pairing.** The sender's page asks the Toss server for a fresh 6-digit code. When the receiver opens the link or types the code, the server introduces the two browsers and passes along the short messages they need to find a route to each other.
2. **Connecting.** The browsers set up a direct WebRTC connection, trying routes over the local network first and then across the internet. Toss reads which route won and shows it.
3. **Sending.** The file names and sizes go to the receiver over that connection, never through the server. After **Accept**, each file streams across in small pieces and is put back together in the receiver's browser.

The Toss server only makes the introduction. It has no upload endpoint, never sees file names or contents, and couldn't store files if it wanted to. The full story, including the transfer protocol and what happens when something goes wrong, is in **[How it works](docs/HOW-IT-WORKS.md)**.

## Privacy and security

- **Your files never touch a server.** They go from browser to browser. The Toss server only relays the short setup messages, and they're capped at 64 KB each.
- **Encrypted in transit.** WebRTC encrypts every connection with DTLS, and the page itself is served only over HTTPS.
- **Nothing is kept.** Codes live in the server's memory and expire after 30 minutes if no one uses them. Received files stay in the receiver's browser tab until they save them.
- **One receiver per code.** Once someone joins, nobody else can.
- **File names are shown as plain text.** Characters that could disguise a file's real type (for example, right-to-left tricks that make `evil.exe` look like `exe.pdf`) are removed, and unusual file types are saved as plain downloads rather than opened.
- **The server learns as little as possible.** Besides passing the setup messages along, it tells the two devices one thing: whether they're connecting from the same network (yes or no, never an address), so Toss can explain a slow route.
- **No accounts, cookies, analytics or ads.** The only outside requests are the QR code library (from cdnjs, locked to a known version) and Google's public server that helps browsers discover their network address.
- **Guessing codes doesn't work.** Joins are rate-limited, and failed attempts are limited more tightly.

## Good to know

- **Both devices need to be online at the same time.** Nothing is stored, so there's nothing to pick up later.
- **Keep both pages open until it finishes.** Closing either one stops the transfer, and the other side is told.
- **Very large files on phones:** received files are held in the browser's memory until saved, so transfers over about 1–2 GB can fail on phones. Toss warns you before accepting more than 1.5 GB.
- **Folders aren't supported yet.** Zip them first.
- **For the fastest transfer, use the same Wi-Fi.** No shared Wi-Fi? Turn on one phone's hotspot and join it from the other device; the files then go straight over that link.
- **Some networks block direct connections,** such as office and guest Wi-Fi that keeps devices apart, strict firewalls and some mobile carriers. If the page says it couldn't connect the devices, it suggests what to try.
- Toss needs a current browser with WebRTC: Chrome, Edge, Firefox or Safari, on a computer or a phone.

## FAQ

<details>
<summary><b>Is it really not uploaded anywhere?</b></summary>

Yes. The files go over a WebRTC connection between the two browsers. The Toss server only helps the browsers find each other, and the messages it passes along can't be bigger than 64 KB. A file never goes through it.
</details>

<details>
<summary><b>What do "Local network" and "Direct · internet" mean?</b></summary>

**Local network:** the two devices found each other on the same Wi-Fi or network, so the files go straight across it and never leave it. This is the fastest route.

**Direct · internet:** the devices are still talking directly, with nothing in between, but through your internet connection, so the slower connection sets the speed. Toss adds a tip on how to get the local route.

**Relayed (TURN):** a network blocked every direct route and a relay server carries the data. It's still encrypted end to end, so the relay can't read it.
</details>

<details>
<summary><b>Is there a size limit?</b></summary>

Toss doesn't set one, but the receiving browser has to hold the files in memory until you save them. Computers handle several gigabytes; phones may struggle above 1–2 GB.
</details>

<details>
<summary><b>How fast is it?</b></summary>

As fast as the route between the two devices. Toss sends over six parallel connections, so it can use nearly all of what your Wi-Fi delivers instead of the fraction a single connection gets. Across the internet, the slower device's upload or download speed is the limit. The browser itself tops out at about 32 MB/s on a fast computer, so a 2 GB file takes a little over a minute at best. When a transfer finishes, Toss shows how long it took and the average speed.

For two devices right next to each other, **AirDrop** (Apple) or **Quick Share** (Android) can be faster still, and Toss offers them on the sending screen where your device supports it. Toss is for everything else: between any two devices, across platforms, anywhere.
</details>

<details>
<summary><b>The code says it has expired. What now?</b></summary>

Codes last 30 minutes if no one joins. Ask the sender to pick the files again for a new code.
</details>

<details>
<summary><b>It couldn't connect the devices. Why?</b></summary>

Some networks don't allow direct device-to-device connections. Office and guest Wi-Fi often keeps devices apart even when they're on the same network; then try a home Wi-Fi, or join one device to the other's hotspot. On different networks, try both on the same Wi-Fi, or switch one of them from mobile data to Wi-Fi (or the other way round).
</details>

<details>
<summary><b>Can it use Bluetooth?</b></summary>

Web pages can't send files over Bluetooth or set up their own Wi-Fi links between devices, and Bluetooth would be far slower than Wi-Fi anyway. What Toss can do is hand your files to **AirDrop**, **Quick Share** or **Nearby sharing**, which use those radios themselves, when the other device is right next to you.
</details>

<details>
<summary><b>Can I send to more than one person?</b></summary>

Each code is for one receiver. To send the same files to someone else, start a new transfer.
</details>

## Feedback

This repo is home base for Toss's community.

- **Found a bug?** [Open an issue](https://github.com/soensingh/toss/issues/new/choose). The form asks for the details that help most, such as the two devices, browsers and networks.
- **Have an idea or a question?** Start a thread in [Discussions](https://github.com/soensingh/toss/discussions).
- **Security issue?** See [SECURITY.md](SECURITY.md) and report it privately.

## Why isn't the source code here?

Toss is closed source. This repository is its public home: what it does, how it works, the changelog, bug reports and discussions. The code lives elsewhere, so there's nothing here to build or send code changes to.

If Toss saves you a cable or an upload, starring this repo helps other people find it.

## License

Copyright (c) 2026 Soen Singh. All rights reserved.

The text, images and artwork in this repository may not be copied, modified or redistributed. See [LICENSE](LICENSE) for details.

The Code of Conduct is adapted from the Contributor Covenant 2.1 (CC BY 4.0).
