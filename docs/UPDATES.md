# Announcing an update

These are the maintainer's steps for recording a change here once it's live on tossit.soensingh.com. Commands assume you run them from this repository's folder with the GitHub CLI (`gh`) logged in.

> [!IMPORTANT]
> This repository is public. Never commit source code, `.env` files, keys or secrets, server names, IP addresses or other infrastructure details, or screenshots that show real people's files or active pairing codes.

## 1. Before you start

- [ ] The change is live on https://tossit.soensingh.com.
- [ ] Any new screenshot uses invented files (the set used so far: `Itinerary.pdf`, `Holiday video.mp4`, `Photos.zip`).

## 2. Update the changelog

In `CHANGELOG.md`, rename `## [Unreleased]` to today's date (`## 2027-01-15`), add a fresh empty `## [Unreleased]` above it, and describe each change for the people who use Toss, not for engineers.

```sh
git add CHANGELOG.md
git commit -m "Changelog: 2027-01-15"
git push
```

## 3. Refresh the images (when screens changed)

The images in `assets/` come from a real transfer between a desktop and a phone browser, captured at 2× and framed in a browser window or phone:

| File | Shows |
|---|---|
| `hero.png`, `hero-dark.png` | The sender's link, QR code and code; the phone mid-transfer |
| `send-steps.png`, `send-steps-dark.png` | Pick files → share → Sent! |
| `receive-steps.png`, `receive-steps-dark.png` | Code entry → Accept → progress → Save |
| `social-preview.png` | 1280×640 link card (upload by hand: Settings → Social preview) |
| `icon.png` | The logo, 256×256 |

Every image has a light and a dark version, picked by the reader's theme through `<picture>` in the README. Keep the pairs in sync.

## 4. Update the write-ups

If the change affects how Toss works, update `docs/HOW-IT-WORKS.md` and the README's feature list, privacy section, limits and FAQ.

## 5. Check before pushing

```sh
grep -rniE "([0-9]{1,3}\.){3}[0-9]{1,3}|password|secret=|api[_-]?key|token=|tailscale|pm2|nginx" --include='*.md' --include='*.yml' . || echo "clean"
```
