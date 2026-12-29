<div align="center">

<img src="assets/icon.png" width="112" height="112" alt="Toss icon: a white arrow arcing across a purple square">

# Toss

**Send files to any device, straight from the browser. Nothing stored.**

Toss sends files to one device or up to eight at once, over direct, encrypted connections.<br>
No account, no app to install, and nothing is ever stored on a server.

[![Open Toss](https://img.shields.io/badge/Open-tossit.soensingh.com-5b5cf0)](https://tossit.soensingh.com)
[![No sign-up](https://img.shields.io/badge/Sign--up-none-8b5cf6)](#privacy-and-security)
[![Up to 8 devices](https://img.shields.io/badge/Send%20to-up%20to%208%20devices-d946ef)](#what-it-does)
[![Encrypted end to end](https://img.shields.io/badge/Encrypted-end%20to%20end-1f9d55)](#privacy-and-security)
[![License: Proprietary](https://img.shields.io/badge/License-Proprietary-555555)](LICENSE)

[Open Toss](https://tossit.soensingh.com) ·
[How it works](docs/HOW-IT-WORKS.md) ·
[Changelog](CHANGELOG.md) ·
[Report a bug](https://github.com/soensingh/toss/issues/new/choose) ·
[Discussions](https://github.com/soensingh/toss/discussions)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.png">
  <img src="assets/hero.png" width="100%" alt="On a laptop, Toss is sending 3 files to 3 devices at once: an iPhone at 23%, a Pixel 9 at 52% and an iPad at 36%, each over the local network, with its speed and time left, and the code and link still shown so more devices can join. On a phone next to it, the iPhone is receiving: a progress ring at 23% with 7.9 MB/s and 24 s left, a route map from the Mac to this iPhone over the local network, and a line saying it is trading pieces with 2 other devices and 97% came from them.">
</picture>

</div>

## What it does

Pick files on one device and open a link on the others. The files travel straight between the browsers.

- **One code, up to 8 devices.** Send the same files to a whole room at once: everyone opens the link or scans the QR code, and each device accepts for itself. More can join while you share.
- **Torrent-style, so everyone finishes sooner.** Files go out as 4 MB pieces. The receiving devices trade pieces with each other, rarest first, so your device doesn't have to upload everything once per receiver. Every piece from another receiver is checked against your device's fingerprint of it before it's used.
- **Direct when it can be, through our server when it can't.** On the same Wi-Fi, files go straight across it and never leave it. When a network won't let two devices reach each other (office Wi-Fi, strict firewalls, many mobile carriers), Toss switches that pair to its relay within about 5 seconds, encrypted on the device first so the server can't read a byte. No more "couldn't connect".
- **Six lanes at once.** Between devices, a transfer runs over several parallel connections. On Wi-Fi, where a single connection slows down every time a packet goes missing, that's 2–3.5× faster in our tests.
- **Nothing to sign up for or install.** It's a web page. Open it, send, close it.
- **Scan a cloud, not a QR code.** Like the cloud an iPhone shows to pair with another one: the sending screen shows a soft, shimmering cloud of particles with the code hidden inside it, and no QR code. On the other device, open Toss, choose **Receive → Scan the cloud**, point the camera at it, and you're connected in about a second. You can also open the link, type the 6-digit code, or tap **Show a QR code instead** to scan with any camera app.
- **You decide what arrives.** Each receiver sees every file name and size first, and nothing downloads until they press **Accept**. The sender sees every device that joins.
- **Live progress, then the time it took.** The sender sees every device's progress, speed and time left. Each receiver sees a progress ring, a bar per file, and how much came from the other devices. At the end, everyone sees how long it took and the average speed.
- **Shows the route.** A small map shows where your files go: your device → (router, internet or the Toss server, if any) → the other device, by name, with the ping. Rename your device to tell them apart.
- **Many files at once.** Up to 200 per transfer. Drop them anywhere on the page.
- **Made for phones too.** Large buttons, a number keypad for the code, the share sheet for the link, and the screen stays on during a transfer where the browser allows it.
- **Light and dark,** following your device's setting.

## How to use it

**To send:**
1. Open [tossit.soensingh.com](https://tossit.soensingh.com) and drop files on the page, or tap to choose them.
2. On the other devices, open Toss and choose **Receive → Scan the cloud**. Or share the link, or read out the 6-digit code. Up to 8 devices can join.
3. Keep the page open until every device says **Received**, then press **Done**.

**To receive:**
1. Go to [tossit.soensingh.com](https://tossit.soensingh.com), choose **Receive** and tap **Scan the cloud**, then point your camera at the cloud on the sending screen. Or open the link, or type the code.
2. Check the file names and sizes, then press **Accept**.
3. Save the files. A single file saves by itself; for several, use **Save all**.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/send-steps-dark.png">
  <img src="assets/send-steps.png" width="100%" alt="Sending in three steps: drop or choose files; share the link, QR code or 6-digit code; then Sent to 3 devices, with each device's time and average speed: the iPhone and Pixel 9 in 34 seconds, the iPad in 39.">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/receive-steps-dark.png">
  <img src="assets/receive-steps.png" width="100%" alt="Receiving on a phone in four steps: type the code or scan; check the three incoming files from the Mac, then Accept; pieces arrive from everyone at once, with a progress ring, a route map from the Mac to this phone over the local network, and a line saying 97% came from the other devices; then 3 files received in 34 seconds, with the average speed and Save for each file or Save all.">
</picture>

## How it works

```mermaid
flowchart LR
    A["Sender's browser"] -- "① pairing and connection setup<br/>(small messages)" --> S(("Toss server"))
    S -- "①" --> B["Receiver A"]
    S -- "①" --> C["Receiver B"]
    A == "② pieces, encrypted<br/>(direct WebRTC)" ==> B
    A == "②" ==> C
    B <== "③ receivers trade pieces" ==> C
    A -. "only if a direct connection fails:<br/>encrypted relay through the server" .-> S
```

1. **Pairing.** The sender's page asks the Toss server for a fresh 6-digit code. Each device that opens the link or types the code joins the room, and the server introduces it to the sender.
2. **Connecting.** Every pair of devices tries a direct WebRTC connection, over the local network first, then across the internet. If that doesn't work within about 5 seconds, the pair switches to Toss's relay: the two browsers agree on a key between themselves and encrypt everything before it leaves, so the server only passes scrambled bytes along. Toss shows which route won.
3. **Sending.** The file names and sizes go to each receiver over its connection. After **Accept**, the receiver asks for the files piece by piece, from the sender and from the other receivers, checks every piece that came from another receiver, and puts the files back together in the browser.

The full story, including the protocol, the checks and what happens when something goes wrong, is in **[How it works](docs/HOW-IT-WORKS.md)**.

## Privacy and security

- **Your files are never stored, and the server can't read them.** Devices that can reach each other send straight between browsers. Devices that can't use Toss's relay, but everything is encrypted in the browser first, with keys only the two devices know, and the relay keeps nothing.
- **Encrypted end to end.** Direct connections use WebRTC's DTLS; the relay uses an ECDH key exchange and AES-GCM. The page itself is served only over HTTPS.
- **Checked pieces.** When devices trade pieces, each one is checked against the sender's SHA-256 fingerprint before it's used. A device that sends a bad piece is cut off.
- **You see who's receiving.** Every device that joins shows up on the sender's screen, by name. Receivers only connect to each other after they've accepted.
- **The camera stays on your device.** Scanning the cloud uses the camera only while the scan screen is open; the picture is read in the page and never sent anywhere.
- **Nothing is kept.** Codes live in the server's memory and can be joined for 30 minutes. Received files stay in the receiver's browser tab until they save them.
- **File names are shown as plain text.** Characters that could disguise a file's real type (for example, right-to-left tricks that make `evil.exe` look like `exe.pdf`) are removed, and unusual file types are saved as plain downloads rather than opened.
- **The server learns as little as possible.** Besides passing setup messages along, it tells devices one thing: whether they're connecting from the same network (yes or no, never an address), so Toss can explain a slow route.
- **No accounts, cookies, analytics or ads.** The only outside requests are the QR code library (from cdnjs, locked to a known version) and Google's public server that helps browsers discover their network address.
- **Guessing codes doesn't work.** Joins are rate-limited, and failed attempts are limited more tightly.

## Good to know

- **Everyone needs to be online at the same time.** Nothing is stored, so there's nothing to pick up later.
- **Keep the sending page open until everyone's done.** If you close it early, receivers finish from each other only if, between them, they already have every piece.
- **Very large files on phones:** received files are held in the browser's memory until saved, so transfers over about 1–2 GB can fail on phones. Toss warns you before accepting more than 1.5 GB.
- **Folders aren't supported yet.** Zip them first.
- **For the fastest transfer, use the same Wi-Fi.** No shared Wi-Fi? Turn on one phone's hotspot and join it from the other device. Transfers through the Toss server work everywhere but are slower: the data crosses the internet twice.
- Toss needs a current browser: Chrome, Edge, Firefox or Safari, on a computer or a phone.

## FAQ

<details>
<summary><b>Is it really not uploaded anywhere?</b></summary>

Never stored, and never readable by us. When two devices can reach each other, the files go straight between them over WebRTC and never touch the server. When they can't, Toss passes the data through its relay, but encrypted in the browser first with a key only the two devices know. The relay forwards the scrambled bytes and keeps nothing.
</details>

<details>
<summary><b>What do "Local network" and "Direct · internet" mean?</b></summary>

**Local network:** the two devices found each other on the same Wi-Fi or network, so the files go straight across it and never leave it. This is the fastest route.

**Direct · internet:** the devices are still talking directly, with nothing in between, but through your internet connection, so the slower connection sets the speed. Toss adds a tip on how to get the local route.

**Via Toss server:** a network blocked every direct route, so the data goes through Toss's relay. It's encrypted end to end, so the server can't read it, but it's slower than a direct route.
</details>

<details>
<summary><b>Why a cloud instead of a QR code? Can my camera app read it?</b></summary>

The cloud looks nicer than a barcode, like the cloud an iPhone shows when it pairs with another iPhone. The code is hidden in how the particles are spread: some patches are slightly denser than their neighbours. Only Toss's own scanner knows how to read that, so a camera app can't: open Toss on the other device and choose **Receive → Scan the cloud**. If you'd rather use a camera app, tap **Show a QR code instead** on the sending screen.

A screen can't show anything that only cameras see (it gives off ordinary light), so the cloud is visible; it just doesn't look like a code.
</details>

<details>
<summary><b>Is there a size limit?</b></summary>

Toss doesn't set one, but the receiving browser has to hold the files in memory until you save them. Computers handle several gigabytes; phones may struggle above 1–2 GB.
</details>

<details>
<summary><b>How fast is it?</b></summary>

As fast as the route between the devices. Toss sends over several parallel connections, so it can use nearly all of what your Wi-Fi delivers instead of the fraction a single connection gets. Across the internet, the slower device's upload or download speed is the limit, and through the Toss server it's slower again. The browser itself tops out at about 32 MB/s on a fast computer, so a 2 GB file takes a little over a minute at best. With several receivers, trading pieces means the sender's upload is shared out instead of repeated for every device. When a transfer finishes, Toss shows how long it took and the average speed.
</details>

<details>
<summary><b>The code says it has expired. What now?</b></summary>

Codes can be joined for 30 minutes. Ask the sender to pick the files again for a new code.
</details>

<details>
<summary><b>It couldn't connect the devices. Why?</b></summary>

This should be rare now: when two devices can't connect directly, Toss switches them to its encrypted relay automatically. If even that fails, one of the devices probably can't reach the internet properly (or a firewall blocks WebSockets). Check both connections and try again, or switch one device between Wi-Fi and mobile data.
</details>

<details>
<summary><b>Can it use Bluetooth?</b></summary>

Web pages can't send files over Bluetooth or set up their own Wi-Fi links between devices, and Bluetooth would be far slower than Wi-Fi anyway. On the same Wi-Fi, Toss already sends straight across it.
</details>

<details>
<summary><b>Can I send to more than one person?</b></summary>

Yes, up to 8 devices per code. Share the same link or code with everyone; each device accepts for itself, and they help each other by trading pieces, so adding devices doesn't multiply the time.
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
