# Security policy

## Supported versions

Toss is a website, so everyone always uses the latest version. Fixes go live for everyone at once.

## Reporting a vulnerability

**Please don't report security problems in public issues or discussions.**

Report them privately, either:

- through GitHub's **Report a vulnerability** button on this repository's [Security tab](https://github.com/soensingh/toss/security), or
- by email to **soensingh@gmail.com** with "Security" in the subject.

Helpful details:

- what you found and what an attacker could do with it;
- steps to reproduce, or a proof of concept;
- the browsers and devices involved;
- whether you've told anyone else.

Please test only with devices and transfers of your own. Don't try to join, watch or disrupt other people's transfers, don't try to guess other people's codes, and don't run load or denial-of-service tests.

## What happens next

- You'll get a reply within a few days confirming the report was received.
- We'll keep you posted while we look into it and work on a fix.
- Once a fix is live, we're happy to credit you in the changelog, if you'd like.

Please give us a reasonable amount of time to fix the issue before you disclose it publicly.

## Scope

In scope: the website at https://tossit.soensingh.com, including the page itself, pairing codes, the signaling server and the transfer between browsers.

Out of scope: denial-of-service attacks, spam, social engineering, automated scanner output without a working impact, bugs in browsers' own WebRTC implementations (please report those to the browser maker), and third-party services we don't control (such as Google's STUN server, cdnjs or Cloudflare).

There's no paid bug bounty at the moment.
