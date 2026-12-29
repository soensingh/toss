# How Toss works

Toss is a web page and a small server. The page does the real work: it connects the browsers to each other and moves the files. The server introduces the browsers, and steps in to pass data along only for devices that can't reach each other directly. When it does, the data is encrypted in the browser first, so the server only ever sees scrambled bytes.

```mermaid
sequenceDiagram
    autonumber
    participant S as Sender's browser
    participant T as Toss server
    participant R as Receiver's browser
    S->>T: create
    T-->>S: created (6-digit code, joinable for 30 min, up to 8 receivers)
    Note over S: Shows the link, QR code and code
    R->>T: join (code)
    T-->>R: joined (who the sender is, same network? yes/no)
    T-->>S: peer-joined (a new device, same network? yes/no)
    R->>T: signal (offer, network candidates)
    T-->>S: signal (passed along as is)
    S->>T: signal (answer, network candidates)
    T-->>R: signal (passed along as is)
    Note over S,R: Direct WebRTC connection, encrypted with DTLS<br/>(or, if that fails within 5 s, the encrypted relay)
    S->>R: manifest (file names, sizes, types)
    R->>S: accept
    R->>T: swarm (I accepted: who else did?)
    Note over R: Connects to the other receivers too
    R->>S: request (piece 7), request (piece 2)…
    S->>R: block (piece 7) + 4 MB…
    R->>S: complete
    Note over S,R: Both show the route and the time taken
```

## 1. Pairing

When you pick files, the page opens a WebSocket to the Toss server and asks for a room. The server answers with a 6-digit code:

- drawn from a cryptographically secure random source;
- unique among active codes, and not reused for a while after it's been used;
- joinable for 30 minutes;
- for one sender and **up to 8 receivers**.

The page turns the code into a link (`https://tossit.soensingh.com/482913`) and a QR code. Opening the link joins automatically; on the home page, **Receive** takes the code by hand.

**Pairing with a cloud.** The sending screen doesn't show a QR code. It shows a soft cloud of particles, like the cloud an iPhone shows to pair with another one, and the code is hidden in it:

- Around a plain core, two rings of the cloud are divided into 32 slices each. Every bit of the code is a pair of neighbouring slices, one slightly denser than the other. Reading a bit only compares two neighbours, so light, exposure, colour and the angle of the camera don't matter.
- The 6-digit code becomes 32 bits: the code plus a 12-bit checksum, scrambled so that a misread or rotated cloud can't pass for another code. The core is a touch denser on the side where the code starts.
- Particles are spread evenly rather than purely at random, so the differences can be small enough to look like a natural cloud and still read cleanly.
- The cloud turns slowly and shimmers; while the code is being created it's a plain cloud, which fades into the coded one.

On the other device, **Receive → Scan the cloud** opens the camera. About ten times a second, Toss finds the cloud in the picture (by its colour), corrects for the camera's angle (from the cloud's shape), finds its size (where the pattern is sharpest), and reads both rings all the way round, in both directions in case the picture is mirrored. When it reads the same code twice, it joins. The camera runs only while that screen is open, and the picture never leaves the device.

In tests with simulated phone-camera pictures (turned, tilted 35°, small, blurred, dim warm light with noise, screen moiré, mirrored), it read the code in every frame; through the real page, scanning took under a second and a half from tapping **Scan**. People who prefer their camera app can tap **Show a QR code instead**: a QR code drawn as shimmering particles, which any camera reads.

The server checks every code's format, refuses to let the sender join their own room or a ninth receiver join, and rate-limits creating and joining rooms per network address, with a much tighter limit on failed joins so codes can't be guessed. After 30 minutes nobody new can join, but devices already in the room carry on.

## 2. Connecting

Every pair of devices that needs to talk gets its own connection: the sender and each receiver, and (once they've accepted) each pair of receivers. The device that joined later starts it.

**Directly, when possible.** The two browsers try to set up a WebRTC connection, exchanging their setup messages through the server: an offer, an answer, and *ICE candidates*, the network addresses each browser can be reached at. The server passes these along unchanged. Candidates come from the device's own network interfaces and from a public STUN server (Google's), which tells a browser what its address looks like from the internet. The browsers try candidate pairs and pick the best route that works: the local network when both devices share one, otherwise straight across the internet. Every WebRTC connection is encrypted with DTLS.

**Through the server, when not.** Some networks block direct connections: office and guest Wi-Fi that keeps devices apart, strict firewalls, many mobile carriers. If a direct connection isn't working within 5 seconds, that pair of devices switches to Toss's relay:

1. The server hands both devices the same one-time tokens, and each opens WebSockets to the relay with them.
2. Once both ends are there, the two browsers agree on a secret key between themselves (ECDH key exchange) and derive two AES-GCM keys from it, one for each direction.
3. From then on, every message is encrypted with those keys before it leaves the browser. The server passes the ciphertext from one side to the other and doesn't keep it.

The relay uses four parallel connections per pair, for the same reason as the lanes below: one connection over a long route can't use the whole line.

**Which route won.** Toss reads the route the browser actually chose and draws it as a small map, sender on the left and receiver on the right, with anything in between:

```
Local network       [Mac]  ──▶  [Android phone]
Direct · internet   [Mac]  ──▶  (Internet)  ──▶  [iPhone]        different networks
                    [Mac]  ──▶  (Your router)  ──▶  [Mac]        same network, out and back in
Via Toss server     [Mac]  ──▶  (Toss server)  ──▶  [iPhone]     encrypted, it can't read it
```

| Badge | Route | What it means |
|---|---|---|
| **Local network** | both ends use their own local address | Straight across the Wi-Fi or local network. The fastest route, and the files never leave it. |
| **Direct · internet** | at least one end is reached through its router's public address | Still device to device, but through the internet connection, so the slower connection sets the speed. Toss adds a tip: the same Wi-Fi, or one phone's hotspot. |
| **Via Toss server** | through Toss's relay | Only when nothing direct works. End-to-end encrypted; slower than a direct route. |

The map shows the ping and how many parallel connections carry the data. The sender sees the full map when one device is connected, and a short route and ping on each device's row when there are several.

## 3. Transferring

Control messages are small JSON messages; file data is binary.

**Lanes.** Between a receiver and the sender, the transfer runs over up to six WebRTC connections at once (two between receivers). On Wi-Fi some packets always go missing, and a single connection slows right down each time one does. Through an emulated Wi-Fi link with 0.1–0.3% packet loss, one connection used only a quarter to a half of the link; six used over 90% of it. With extra lanes open, the first connection carries only control messages, so they never wait behind file data.

**Pieces.** Both sides cut the files into 4 MB pieces the same way. Receivers ask for pieces, and whoever has them sends them on any free lane. A receiver keeps a few requests waiting with every device it's connected to, so no lane ever sits idle.

**Torrent-style trading.** With several receivers, they connect to each other once they've accepted and swap pieces:

- each receiver tells the others which pieces it has, and announces every new one;
- it asks the other receivers first, and picks the **rarest** piece, the one the fewest others have, so pieces spread quickly;
- the sender then mostly sends pieces nobody has yet, instead of uploading every file once per device;
- near the end, a piece still on its way from a slow device can also be asked from another, and the first copy wins;
- a receiver keeps helping the others after it finishes, for as long as its page stays open.

**Checking pieces.** A piece from another receiver could be damaged, by accident or on purpose. So as soon as two devices are receiving, the sender computes each piece's SHA-256 fingerprint and sends it to every receiver. A piece from another receiver is used only if its fingerprint matches the sender's. A device that sends a bad piece is disconnected and isn't connected to again.

| Message | From | What it means |
|---|---|---|
| `manifest` | sender | The list of files: name, size and type. This is the first thing the receiver sees. |
| `accept` / `decline` | receiver | The receiver's answer. Nothing is sent before `accept`. |
| `request`, `cancel` | whoever needs a piece | Please send this piece / not needed any more. |
| `block`, data | whoever has it, on any lane | One piece: which one and how big, then the bytes. |
| `hash` | sender | A piece's SHA-256 fingerprint, for checking copies from other receivers. |
| `bitfield`, `have` | receiver to receiver | Which pieces this device has / a new piece it just got. |
| `progress`, `complete` | receiver to sender | How much has arrived (twice a second) / every byte arrived. |
| `hello` | either | First thing on a connection: this device's name, kind (computer, phone, tablet) and browser, and how many lanes it can take. Sent again after a rename. |
| `route`, `lane`, `ping`, `stop` | either | Route agreement, extra-lane setup, a keep-alive, and "stopped". |

**Device names.** Browsers don't let a web page read the computer's own name, so Toss names each device from its browser: "Mac", "iPhone", "Windows PC", or on Android the phone's model. Tap **Rename** on your own device to choose a name; it's kept in that browser only. Names go device to device over the encrypted connection, never through the server, and are always shown as plain text.

**Keeping memory in check.** The sender reads files in 64 KB slices, one ahead of what it's sending, and pauses a lane while more than 4 MB waits in it. A 4 GB file is never loaded into memory on the sending side. On the receiving side, each piece is kept as it arrives; a file is assembled from its pieces when the last one lands, and offered with a **Save** button. A single file saves by itself; several get **Save all**. Until they're saved, files exist only in that browser tab.

**Progress.** The sender sees each device's progress, speed, time left and route. The receiver sees a progress ring with speed and time left, a line for the files, and how much came from other receivers. At the end, both sides show the **time taken** and the average speed.

## 4. When something goes wrong

| Situation | What Toss does |
|---|---|
| Nobody joins within 30 minutes | The code expires, and the sender is told to start again. |
| The devices can't connect directly | They switch to the encrypted relay automatically, within about 5 seconds. |
| A receiver declines | The sender's list says "Declined"; others can still join and receive. |
| A receiver cancels or closes the page | The sender's list says where it stopped, usually within seconds. Other receivers aren't affected. |
| The sender stops sharing or closes the page | Receivers are told. If the other receivers together still have every missing piece (and its fingerprint), they finish from each other. |
| A device sends a damaged piece | It's thrown away, that device is cut off, and the piece comes from someone else. |
| A connection goes quiet | Every connection carries a small keep-alive; a silent one is dropped and its pieces asked from others. |
| A file can't be read on the sender's device | The transfer stops with the file's name, and the receivers are told. |
| Someone tries to leave mid-transfer | The browser asks them to confirm. The receiver is also asked while they have files they haven't saved. |

Direct connections don't need the server once they're open: they keep going even if the server restarts.

## 5. Security model

- **The server never sees your files or file names.** Direct connections don't touch it. Relayed ones pass through it only as ciphertext, under keys the two browsers agreed on themselves, and nothing is stored.
- **Receivers only see each other after accepting.** Joining with the code and declining doesn't connect a device to the other receivers.
- **Checked pieces.** Pieces from other receivers must match the sender's SHA-256 fingerprint.
- **The server keeps addresses to itself.** It uses them only for rate limits and the yes/no "same network" hint. (As with any direct connection, devices that connect directly see each other's public address; browsers keep local addresses hidden.)
- **Untrusted file names.** A file name comes from another device, so Toss always displays it as plain text, never as HTML. Control characters, right-to-left overrides (which can make `evil.exe` look like `exe.pdf`) and path separators are removed, and long names are shortened while keeping the extension.
- **Safe saving.** Received files keep their type only if it's on a short list of everyday types. Anything else is saved as a generic download. Files are always saved, never opened in the page.
- **Consent first.** Nothing downloads until the receiver presses **Accept**, and the sender sees every device that joins.
- **A locked-down page.** A strict Content Security Policy allows scripts only from Toss itself and one pinned library (the QR code generator, checked with a Subresource Integrity hash), with no inline scripts. The page can't be framed by other sites, and it sends no referrer.
- **No tracking.** No accounts, cookies, analytics, ads or external fonts.

**A limit worth knowing about:** the browsers trust the server to pass their setup messages along honestly, for WebRTC as for the relay's key exchange. A compromised server could, in principle, put itself in the middle of a new connection. What the encryption rules out is anyone on the way, including the server, reading the data passively. A planned improvement is a short safety code that both people can compare on screen.

## 6. Limits and what's next

- **Received files are held in memory** until saved, so very large transfers (over about 1–2 GB) can fail on phones. Next: saving straight to disk while receiving, on browsers that allow it.
- **Everyone must be online at the same time.** Nothing is stored, so there's nothing to pick up later.
- **Speed is set by the route and the browser.** On the same Wi-Fi, the Wi-Fi itself is usually the limit; across the internet, the slower connection. The browser's own ceiling was about 32 MB/s on a fast computer, so 2 GB takes a little over a minute at best. Relayed transfers are slower than direct ones: they cross the internet twice and share the server's connection.
- **No Bluetooth.** Web pages can't send over Bluetooth or create their own Wi-Fi links.
- **No resume.** If a connection drops for good, start again with a new code.
- **No folders yet.** Zip them first. Up to 200 files and 8 receivers per code.
