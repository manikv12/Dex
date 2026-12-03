# Self-host Dex

Dex runs its hub and bot desktops on a Linux server you control. The Mac and web clients connect after you link the server to your Dex account.

## 1. Choose a host

Use a dedicated or clean machine running **Ubuntu 22.04 or 24.04**, or **Debian 12 or 13**, on **x86-64 (Intel or AMD)**. Start with at least **4 GB RAM** and **20 GB free disk**. Ports **80 and 443** must be available, and you need `sudo` access. This setup is for Linux; the Mac app is a client.

An existing compatible machine avoids a VPS bill. If you use a VPS, check the plan price. Follow the [official setup guide](https://developingadventures.com/dex/#server) for network and HTTPS requirements before changing firewall or router rules.

## 2. Install from the official release

Open [Dex Server Releases](https://github.com/manikv12/dex-server/releases/latest) and review the release you intend to install. On the Linux host:

```bash
curl --fail --silent --show-error --location \
  https://github.com/manikv12/dex-server/releases/latest/download/install.sh \
  --output dex-install.sh
less dex-install.sh
sudo bash dex-install.sh
```

The installer makes system changes, including setting up Docker, the Dex hub, and the components for bot desktops. Read it before running it on a machine you care about. Official releases also provide the server archive, checksum and signature. Do not substitute an installer from an unknown source.

## 3. Link your clients

1. Open the setup link printed by the installer. If your version shows a QR code, scan it on your phone. Treat the link and QR code as private.
2. Sign in with the **same Dex account** you use in the app and finish linking the server.
3. Open the [web client](https://dexbot-app.web.app/app/) or [Mac app](https://developingadventures.com/dex) and sign in to that account. Follow any device-approval prompt, then create or open a bot.
4. If a feature needs an AI-provider account, connect an eligible account from the app. Provider limits and charges are separate from the cost of hosting Dex.

For iPhone or iPad without a native beta invitation, use Safari and **Share → Add to Home Screen**.

## Troubleshooting

- If setup stops before installation, double-check Linux version, CPU architecture, memory, disk, and port availability.
- If your bots don't show up, check that the server link completed and both clients use the same Dex account.
- For an install problem, check the [server repository](https://github.com/manikv12/dex-server). For app feedback, use [Dex issues](https://github.com/manikv12/Dex/issues). Don't paste your private link, credentials, or raw logs into an issue.
