<h1 align="center">Dex</h1>

<p align="center"><strong>Give each job its own bot.</strong><br>
Run Dex on a Linux server you control, then use it from your Mac, phone, or browser.</p>

<p align="center">
  <a href="https://developingadventures.com/dex">Product site</a> ·
  <a href="https://dexbot-app.web.app/app/">Open Dex on the web</a> ·
  <a href="#get-dex">Get the apps</a> ·
  <a href="docs/self-hosting.md">Self-hosting guide</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/dex-glass-dark.jpg">
  <img src="assets/dex-glass-light.jpg" alt="Dex for Mac in Demo Mode, showing a still lineup of Plush, Matte, and Classic bots and DexBot’s progress in the chat.">
</picture>

Captured in the native Dex Mac app, in Demo Mode, with a dune backdrop behind the glass. [Light](assets/dex-glass-light.jpg) · [Dark](assets/dex-glass-dark.jpg)

Dex lets you keep different jobs in separate bots. A bot can use a Linux desktop on your server while you follow its progress and take control when needed. The Mac app, phone apps, and web client are ways to reach the same linked server.

## Get Dex

| Platform | Where to start |
| --- | --- |
| **macOS (Apple silicon)** | [Download the Mac preview](https://developingadventures.com/dex/download?file=Dex-0.2.6-mac.dmg&source=website). Requires macOS 14 or later. |
| **macOS (Intel)** | [Download the older Intel preview](https://developingadventures.com/dex/download?file=Dex-0.2.2-mac.dmg&source=website) or use the web app for the current experience. |
| **Web** | [Open Dex in your browser](https://dexbot-app.web.app/app/). Sign in and link your server if it isn't already linked. |
| **iPhone and iPad** | Native preview is by TestFlight invitation. Without an invite, open Dex in Safari and use **Share → Add to Home Screen**. |
| **Android** | Native app is in testing. Use the web app if you don't have test access. |

## Run the server

The [Dex Server repository](https://github.com/manikv12/dex-server) contains the public installer and desktop-image build files. The packaged Linux hub is published under [server releases](https://github.com/manikv12/dex-server/releases/latest).

Start with an **x86-64 Linux machine** running Ubuntu 22.04 or 24.04, or Debian 12 or 13. The installer expects at least **4 GB RAM**, **20 GB free disk**, and **ports 80 and 443** available. Then follow the [self-hosting guide](docs/self-hosting.md) to install and privately link it to your Dex account.

## What can run without a hosting bill?

- **Use hardware you already own.** A compatible home server or dedicated Linux machine can run Dex without renting a VPS. Power, internet, and hardware still have costs.
- **Use the preview clients.** Start with the Mac download or web app; the native iPhone and Android versions have limited test access.
- **Bring your own supported AI account.** Eligibility, usage limits, API charges, and subscriptions depend on the provider. A free client or installer does not make model usage free.

Self-hosting runs the hub and bot desktops on your machine. The current clients still use Dex account linking and the services you choose, so this isn't an offline setup.

## A look at Dex on mobile

Android sample workspace. These screens use demo data.

<table>
  <tr>
    <th>Different bots for different jobs</th>
    <th>See a suggested action before approving it</th>
  </tr>
  <tr>
    <td align="center"><img src="assets/dex-mobile-bots.png" width="250" alt="Dex mobile sample workspace with Penny, Atlas, Scout, Sage, and Coach Mo"></td>
    <td align="center"><img src="assets/dex-mobile-chat.png" width="250" alt="Dex mobile sample chat with a comparison table and an approval card"></td>
  </tr>
</table>

## Moving toward open source

This repo is the public home for Dex documentation and feedback. Today, the installer and Linux desktop-image build files are public to inspect, and the hub is available as a package. The full hub and client source, including the iOS project, is not published here. Availability as a download does not make a component open source.

The direction is to release more of Dex over time. The next steps are to separate deployable components from private configuration, review dependency and asset licensing, and publish source and reproducible build instructions for the components that are ready. Each source release will identify what it covers and include its license. There is no release date for the full codebase yet.

[Report a bug or suggest a feature](https://github.com/manikv12/Dex/issues). Share your platform, app version, and a short reproduction. Keep credentials, pairing links, and private logs out of public issues.
