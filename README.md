<p align="center">
  <img src="https://firewallguard.netlify.app/favicon.svg" width="96" alt="FirewallGuard logo">
</p>

<h1 align="center">FirewallGuard</h1>

<p align="center">
  <b>Choose what gets online on your Windows PC.</b><br>
  A simple switch on the firewall that's already built into Windows.
</p>

<p align="center">
  <a href="https://github.com/primebenchhardware-cpu/FirewallGuard/releases/latest"><img src="https://img.shields.io/github/v/release/primebenchhardware-cpu/FirewallGuard?label=version&color=ff7a1a" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/status-beta-ff7a1a" alt="Beta">
  <img src="https://img.shields.io/badge/platform-Windows%2064--bit-0c0c0d" alt="Windows 64-bit">
  <a href="https://github.com/primebenchhardware-cpu/FirewallGuard/releases"><img src="https://img.shields.io/github/downloads/primebenchhardware-cpu/FirewallGuard/total?color=ff7a1a" alt="Downloads"></a>
</p>

<p align="center">
  <a href="https://github.com/primebenchhardware-cpu/FirewallGuard/releases/latest/download/FirewallGuard-Setup.exe"><b>⬇ Download the installer</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/primebenchhardware-cpu/FirewallGuard/releases/latest/download/FirewallGuard-Portable.exe"><b>Portable version</b></a>
  &nbsp;·&nbsp;
  <a href="https://firewallguard.netlify.app/"><b>Website and live demo</b></a>
</p>

---

> [!IMPORTANT]
> **FirewallGuard is in beta.** It works, but you may run into bugs, and things can still change. If something goes wrong, open Settings and choose **Restore original settings**.

## What it does

| | |
|---|---|
| 🧱 **Block any app** | Finds your programs in the Start menu, desktop, installed programs and running apps. Switch one on to cut it off. |
| 🌐 **Block websites and IPs** | Type a site, an IP address or a whole range. It applies to every app on the PC. |
| 📡 **See who is connected** | Live Connections lists the apps using the network right now. Select one to block it. |
| 📊 **Traffic per app** | Your speed right now, and how much data each app used today or over 7 or 30 days. |
| 🔔 **Alerts for new programs** | Get told the first time a program goes online, and see which ones were stopped. |
| 🗂️ **Block a whole folder** | Cut off every program in a folder at once. FirewallGuard keeps watching for new ones. |
| 🔒 **Lockdown** | One switch blocks all internet traffic for every app until you turn it off. |
| 🛡️ **Block incoming connections** | One switch so nothing can connect to this PC. |
| 📁 **Share a folder** | Send a link and an access code. The other PC only needs a web browser. Cloudflare links work from any network, with no router setup. |
| ↩️ **Restore original settings** | Removes everything FirewallGuard blocked and puts your firewall back how it was. |

**Simple mode** keeps it to switches and search boxes. **Advanced mode** (in Settings) adds rules by port, protocol, address and direction, every rule Windows Firewall already has, automations, and Network Tools such as custom DNS.

## Get started

1. Download the **[installer](https://github.com/primebenchhardware-cpu/FirewallGuard/releases/latest/download/FirewallGuard-Setup.exe)** (about 20 MB, recommended) or the **[portable version](https://github.com/primebenchhardware-cpu/FirewallGuard/releases/latest/download/FirewallGuard-Portable.exe)** (about 26 MB, nothing to install).
2. Run it and approve the administrator prompt. Windows only lets administrators change firewall rules.
3. Make sure Windows Defender Firewall is on. FirewallGuard creates its rules there.

> [!NOTE]
> The app isn't signed with a publisher certificate yet, so Windows may show **"Windows protected your PC"**. Click **More info**, then **Run anyway**.

**Check your download:** each [release](https://github.com/primebenchhardware-cpu/FirewallGuard/releases) lists the file's SHA-256. In PowerShell, run `Get-FileHash .\FirewallGuard-Setup.exe` and compare.

## Folder sharing: read this first

> [!WARNING]
> Anyone on the internet who has your link **and** access code can open what you share. Share one folder rather than a whole drive, and turn shares off when you don't need them.

- After 5 wrong codes, that address is locked out for 5 minutes.
- Access codes need at least 6 letters or numbers, and 8 for internet shares.
- **Cloudflare links** work from any network with no router setup and no browser warning. The first time, FirewallGuard downloads Cloudflare's official tool (about 60 MB).
- **Direct links** open a port on your router instead. Some routers and internet providers (CGNAT) don't allow that, and the other browser warns about the certificate once.
- Sharing stops when you close the app, unless you turn on **background sharing** in Settings.
- Folder sharing hasn't had an independent security review yet. Prefer no sharing at all? [Version 1.0.0](https://github.com/primebenchhardware-cpu/FirewallGuard/releases/tag/v1.0.0) has none.

## Good to know

<details>
<summary><b>Does it replace Windows Firewall?</b></summary>

No. It creates rules in Windows Defender Firewall, so that firewall must be on for your blocks to work.
</details>

<details>
<summary><b>Can a blocked website still open?</b></summary>

Sometimes. A browser with "Secure DNS" turned on can skip website blocks. The surest fix is to block the browser itself.
</details>

<details>
<summary><b>Is there anything it can't block?</b></summary>

Windows system processes can't be blocked by program. Lockdown covers all traffic if you need to stop everything.
</details>

<details>
<summary><b>How do I uninstall it?</b></summary>

Open Settings and choose **Restore original settings** first. Then uninstall it from Windows Settings → Apps, or for the portable version just delete the file.
</details>

## Requirements

- 64-bit Windows
- Administrator rights
- Windows Defender Firewall turned on
- Microsoft Edge WebView2, which Windows 11 already has. If it's missing, FirewallGuard opens the download page.

---

<p align="center"><a href="https://firewallguard.netlify.app/">firewallguard.netlify.app</a></p>
