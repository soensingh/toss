# How Toss works

Toss is a web page and a small signaling server. The page does the real work: it opens a WebRTC connection between two browsers and streams the files over it. The server only introduces the two browsers to each other.

```mermaid
sequenceDiagram
    autonumber
    participant S as Sender's browser
    participant T as Toss server
    participant R as Receiver's browser
    S->>T: create
    T-->>S: created (6-digit code, expires in 30 min)
    Note over S: Shows the link, QR code and code
    R->>T: join (code)
    T-->>R: joined (same network? yes/no)
    T-->>S: peer-joined (same network? yes/no)
    S->>T: signal (offer, network candidates)
    T-->>R: signal (relayed as is)
    R->>T: signal (answer, network candidates)
    T-->>S: signal (relayed as is)
    Note over S,R: Direct WebRTC connection, encrypted with DTLS
    S->>R: manifest (file names, sizes, types)
    R->>S: accept
    S->>R: file-start, the file in 64 KB pieces, file-end (for each file)
    S->>R: done
    R->>S: complete
    Note over S,R: Both show the route and the time taken
```

## 1. Pairing

When you pick files, the page opens a WebSocket to the Toss server and asks for a room. The server answers with a 6-digit code:

- drawn from a cryptographically secure random source;
- unique among active codes, and not reused for a while after it's been used;
- valid for 30 minutes if nobody joins;
- for exactly one sender and one receiver.

The page turns the code into a link (`https://tossit.soensingh.com/482913`) and a QR code. Opening the link joins automatically; on the home page, **Receive** takes the code by hand.

When the receiver joins, the server tells both browsers one more thing: whether they're connecting from the same network (the same public address, or the same IPv6 network). It sends only yes or no, never an address. Toss uses it to explain a slow route or a failed connection.

The server checks every code's format, refuses to let anyone join a room that already has a receiver or their own room, and rate-limits creating and joining rooms per network address, with a much tighter limit on failed joins so codes can't be guessed.

## 2. Connecting

Once both browsers are in the room, the sender starts a WebRTC connection and the two browsers exchange their setup messages through the server: an offer, an answer, and *ICE candidates*, the network addresses each browser can be reached at. The server passes these along unchanged and doesn't look inside them. Each message is capped at 64 KB, so the server physically can't be used to carry file data.

- **Candidates** come from the device's own network interfaces and from a public STUN server (Google's), which tells a browser what its address looks like from the internet.
- The browsers try candidate pairs and pick the best route that works: the local network when both devices share one, otherwise straight across the internet.
- If no direct route exists, WebRTC can fall back to a **TURN** relay. The data stays encrypted end to end, so a relay can't read it. A relay is always the last choice: whenever the devices can reach each other on the local network, that route wins.

**Which route won.** Toss reads the route the browser actually chose from WebRTC's connection statistics and draws it as a small map, sender on the left and receiver on the right, with anything in between:

```
Local network       [Mac]  ──▶  [Android phone]
Direct · internet   [Mac]  ──▶  (Internet)  ──▶  [iPhone]        different networks
                    [Mac]  ──▶  (Your router)  ──▶  [Mac]        same network, out and back in
Relayed (TURN)      [Mac]  ──▶  (Relay server)  ──▶  [iPhone]
```

The map also shows the ping (the round trip between the two devices) and, underneath, the Toss server, which only introduced them. The routes are:

| Badge | Route | What it means |
|---|---|---|
| **Local network** | both ends use their own local address | Straight across the Wi-Fi or local network. The fastest route, and the files never leave it. |
| **Direct · internet** | at least one end is reached through its router's public address | Still device to device, but through the internet connection, so the slower connection sets the speed. Toss adds a tip: the same Wi-Fi, or one phone's hotspot. |
| **Relayed (TURN)** | through a relay server | Only when nothing direct works. |

Browsers hide each other's local addresses, so sometimes one side can't tell which route it's on. The two browsers then compare notes over the connection (a `route` message), and the more specific answer wins.

If both devices are on the same network but it keeps devices apart (common on office and guest Wi-Fi), there may be no route at all. Toss then says so and suggests a home Wi-Fi or a phone's hotspot.

Every WebRTC connection is encrypted with DTLS. There's no unencrypted mode to fall back to.

## 3. Transferring

The files travel over WebRTC **DataChannels** that are ordered and reliable, so every piece arrives, in order. Control messages are small JSON messages; file data is binary.

**Six lanes.** Once the two browsers have said hello, the sender opens up to five more connections next to the first one, set up through it, so the server never sees them. Each file is cut into 4 MB blocks, and every lane takes the next free block as soon as it's done with the last. The receiver puts the blocks back in place and only builds a file once its blocks cover it exactly, end to end.

Why: on Wi-Fi some packets always go missing, and a single connection slows right down each time one does. Through an emulated Wi-Fi link with 0.1–0.3% packet loss, one connection used only a quarter to a half of the link; six used over 90% of it. On a perfect link, six are no slower than one.

If the other browser runs an older version of Toss, the transfer uses one connection, as before.

| Message | From | What it means |
|---|---|---|
| `manifest` | sender | The list of files: name, size and type. This is the first thing the receiver sees. |
| `accept` / `decline` | receiver | The receiver's answer. Nothing is sent before `accept`. |
| `block`, data | sender, on any lane | One 4 MB block of a file: which file, where in it, how big, then the bytes. |
| `file-start`, data, `file-end` | sender | One whole file, in 64 KB pieces (with an older version on the other side). |
| `done` | sender | Every file has been sent. |
| `complete` | receiver | Every byte arrived. Only now does the sender's page say **Sent!** |
| `cancel` | either | The person on the other end stopped the transfer. |
| `hello` | either | First thing on the connection: this device's name, kind (computer, phone, tablet) and browser, for the route map, and how many lanes it can take. Sent again after a rename. |
| `lane` | either | Sets up an extra lane through the main connection. |
| `route` | either | Which route this side sees, so both maps agree. |

Older versions ignore `hello` and `route`.

**Device names.** Browsers don't let a web page read the computer's own name, so Toss names each device from its browser: "Mac", "iPhone", "Windows PC", or on Android the phone's model. Tap **Rename** on your own device to choose a name; it's kept in that browser only. Names go device to device over the encrypted connection, never through the server, and are always shown as plain text.

**Keeping memory in check.** The sender reads each file in 64 KB slices, one slice ahead of what it's sending. If more than 8 MB is waiting in the connection's send buffer, it pauses until the buffer drains below 1 MB. A 4 GB file is never loaded into memory on the sending side.

**On the receiving side,** pieces are gathered into a file in the browser (folded together every 32 MB) and offered with a **Save** button. A single file saves by itself; several get **Save all**. Until they're saved, files exist only in that browser tab.

**Progress** is measured on both sides: a bar per file, the percentage, a speed averaged over the last few seconds, and the time left. When everything has arrived, both sides show the **time taken**, from **Accept** to the last byte, with the average speed, for the whole transfer and for each file.

## 4. When something goes wrong

| Situation | What Toss does |
|---|---|
| Nobody joins within 30 minutes | The code expires, and the sender is told to start again. |
| The receiver declines | The sender sees "They declined the files". |
| Either person closes the page or cancels, before or during the transfer | The other side is told straight away, and unfinished files are marked as stopped. |
| The connection drops | Toss waits briefly in case it recovers, then reports the lost connection. |
| The devices can't reach each other | Toss explains that the network blocked a direct connection and suggests trying the same Wi-Fi. |
| A file can't be read on the sender's device | The transfer stops with the file's name, and the receiver is told. |
| Someone tries to leave mid-transfer | The browser asks them to confirm, on both sides. The receiver is also asked while they have files they haven't saved. |

Once the DataChannel is open, the transfer no longer needs the server at all: a transfer already in progress keeps going even if the server restarts.

## 5. Security model

- **Files and file names never reach the server.** The manifest and the data go over the encrypted DataChannel.
- **The server keeps addresses to itself.** It uses them only for rate limits and the yes/no "same network" hint. (As with any direct connection, each browser's setup messages include its public address, so the two devices do see each other's; browsers keep local addresses hidden.)
- **Untrusted file names.** A file name comes from the other device, so Toss treats it as untrusted: it's always displayed as plain text, never as HTML. Control characters, right-to-left overrides (which can make `evil.exe` look like `exe.pdf`) and path separators are removed, and long names are shortened while keeping the extension.
- **Safe saving.** Received files keep their type only if it's on a short list of everyday types. Anything else is saved as a generic download. Files are always saved, never opened in the page.
- **Consent first.** Nothing downloads until the receiver presses **Accept**.
- **A locked-down page.** A strict Content Security Policy allows scripts only from Toss itself and one pinned library (the QR code generator, checked with a Subresource Integrity hash), with no inline scripts. The page can't be framed by other sites, and it sends no referrer.
- **No tracking.** No accounts, cookies, analytics, ads or external fonts.

**A limit worth knowing about:** in WebRTC, the two browsers trust the signaling server to pass their setup messages along honestly. A compromised signaling server could, in principle, put itself in the middle of a new connection. A planned improvement is a short safety code, derived from both ends' encryption fingerprints, that both people can compare on screen.

## 6. Limits and what's next

- **Received files are held in memory** until saved, so very large transfers (over about 1–2 GB) can fail on phones. Next: saving straight to disk while receiving, on browsers that allow it.
- **Both people must be online at the same time.** Nothing is stored, so there's nothing to pick up later.
- **Speed is set by the route and the browser.** On the same Wi-Fi, the Wi-Fi itself is usually the limit; across the internet, the slower connection. The browser's own ceiling was about 32 MB/s on a fast computer, so 2 GB takes a little over a minute at best.
- **No Bluetooth.** Web pages can't send over Bluetooth or create their own Wi-Fi links. For two devices side by side, the sending screen offers **AirDrop**, **Quick Share** or **Nearby sharing** where the device supports it; that transfer is done by the operating system, not by Toss.
- **No resume.** If the connection drops, start again with a new code.
- **No folders yet.** Zip them first. Up to 200 files per transfer.
