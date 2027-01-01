🌐 **English** · <a href="README.pt-BR.md">Português</a> · <a href="README.es.md">Español</a>

<p align="center">
  <a href="https://davifreire87.github.io/copypaste-app/?lang=en"><img src="arte/capa.svg" alt="8-bit drawing: text, photos and files jump from a Mac to a Windows computer, and from Windows to the Mac" width="100%"></a>
</p>

<h1 align="center">Copy on one. Paste on the other.</h1>

<p align="center"><b>Share what you copy between your computers, whether they run the same system or different ones.</b><br>Text, images and files go straight from one to the other, with post-quantum cryptography.</p>

<p align="center">
  <a href="https://github.com/davifreire87/copypaste-app/releases/latest/download/copypaste.exe"><b>⬇ Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/davifreire87/copypaste-app/releases/latest/download/copypaste-mac.tar.gz"><b>⬇ Download for Mac</b></a>
  &nbsp;·&nbsp;
  <a href="https://davifreire87.github.io/copypaste-app/?lang=en">See the page</a>
</p>

## How it works

<img src="arte/passos.svg" alt="Three steps: open it on both computers, type the code the first time, copy and paste" width="100%">

1. **Open it on both.** Just an icon appears, near the clock on Windows and at the top of the screen on a Mac.
2. **Connect just once.** The first time, click `Show code` on one and `Join a group…` on the other. After that they connect on their own, with no code.
3. **Copy and paste.** With the usual shortcuts, in both directions, including between two Windows PCs or two Macs.

## Secure from start to finish

<img src="arte/seguranca.svg" alt="A Mac and a Windows computer linked directly, with a padlock on the way" width="100%">

| | |
|---|---|
| ⚛️ **Post-quantum cryptography** | Ready for the age of quantum computers: ML-KEM-768, the NIST standard, added to X25519 on every connection |
| 🔒 **End to end** | Everything leaves one computer encrypted and is only opened on the other, with ChaCha20-Poly1305 and the Noise protocol |
| 🏠 **Direct, no server** | Your content travels over your network. Never through the internet, a cloud or us |
| 👤 **No account, no sign-up** | No email, no login, none of your data |
| 🔢 **A code that guards the door** | Valid for 2 minutes, works once and is canceled after 3 mistakes |
| 🗝️ **Key kept in the vault** | In the Mac Keychain and in Windows Credential Manager |
| 🧹 **The app keeps no history** | Text and images are never written to disk. Files go through a temporary folder, cleared when you quit the app |

> **You're in control.** About to copy something that should stay on this computer, like a password? Click `Pause` in the icon's menu. Nothing leaves until you resume.

## Everything you copy day to day

| You copy | What happens |
|---|---|
| Text, links, notes | Arrive on their own, with accents and emoji |
| Images and screenshots | Arrive on their own |
| Photos, documents and other files | Arrive on their own, one or several at once |
| Files adding up to more than 100 MB | You pick the moment: click `Receive` in the icon's menu |

## Does it work on my computer?

| System | Version |
|---|---|
| **Windows** | Windows 10 or later, [64-bit](https://github.com/davifreire87/copypaste-app/releases/latest/download/copypaste.exe) |
| **Mac** | macOS 13 Ventura or later, on Macs with Intel or Apple silicon (M1 onwards) |

## Install

**On Windows**

1. Download [copypaste.exe](https://github.com/davifreire87/copypaste-app/releases/latest/download/copypaste.exe) and put it in a permanent folder.
2. Open it and confirm the [Windows prompts](#on-windows).
3. The icon appears near the clock. If it is behind the **^** arrow, drag it out.

**On Mac**

1. Download [copypaste for Mac](https://github.com/davifreire87/copypaste-app/releases/latest/download/copypaste-mac.tar.gz), open the package and open the app.
2. Confirm the [Mac prompts](#on-mac).
3. Click `Move`: the app goes to **Applications**, and the icon appears in the menu bar, at the top of the screen.

**To connect, the first time:** on one computer, click the icon and then `Show code`. On the other, `Join a group…`. When the menu shows `Connected:`, you're ready.

**Always on the latest version:** copypaste keeps itself up to date, and you don't have to do anything. You need the latest version to use it, and the app takes care of that for you.

## The Windows and Mac prompts

The first time you open an app downloaded from the internet, Windows and the Mac ask you to confirm. That's their protection at work. **Confirm only if you downloaded copypaste from this page.**

### On Windows

<table>
<tr>
<td width="50%" valign="top">
<img src="arte/alerta-smartscreen.svg" alt="Blue Windows warning" width="100%">
<br><b>Windows protected your PC</b>
<br><br>Windows checks with you about new apps you download from the internet.
<br><br><b>What to do:</b> click <b>More info</b> and then <b>Run anyway</b>.
</td>
<td width="50%" valign="top">
<img src="arte/alerta-firewall.svg" alt="Firewall question" width="100%">
<br><b>The firewall asks whether the app can use the network</b>
<br><br>The network is how what you copy on the other computer arrives.
<br><br><b>What to do:</b> check only <b>Private networks</b> and click <b>Allow</b>.
</td>
</tr>
</table>

### On Mac

<table>
<tr>
<td width="50%" valign="top">
<img src="arte/alerta-gatekeeper.svg" alt="Mac warning, with the arrow on Done" width="100%">
<br><b>The Mac says it can't verify the app</b>
<br><br>The Mac checks with you about apps you download from the internet.
<br><br><b>What to do:</b> click <b>Done</b> (or <b>OK</b>). Then, in <b>System Settings</b> › <b>Privacy &amp; Security</b>, click <b>Open Anyway</b>.
</td>
<td width="50%" valign="top">
<img src="arte/alerta-chaves.svg" alt="Keychain password prompt" width="100%">
<br><b>copypaste wants to use the Keychain</b>
<br><br>It's the Mac's vault, where your group's key is kept. The Mac is the one asking for the password, and the app never sees it.
<br><br><b>What to do:</b> type your user password and click <b>Always Allow</b>.
</td>
</tr>
</table>

The Mac also tells you the app will open at startup, which you turn on and off in the icon's menu. On macOS 15 or later, it asks about the **local network**, which is how your computers find each other: click **Allow**. After that, new versions come in on their own.

## Common questions

<details><summary><b>Do I need to type the code every time?</b></summary><br>No. Only the first time. After that, the computers connect on their own whenever they are on the same network.</details>
<details><summary><b>Can someone on my network see what I copy?</b></summary><br>Everything travels encrypted, and only the computers you connected have the key to open it.</details>
<details><summary><b>Do I need the internet?</b></summary><br>To download the app and to keep it up to date: it connects at least once every 24 hours of use. What you copy still goes straight over your own network, by Wi-Fi or cable.</details>
<details><summary><b>How do I get the computers to find each other?</b></summary><br>Keep both on the same network with copypaste open. On Windows, set the network as a <b>Private network</b> and allow the app through the firewall.</details>
<details><summary><b>I got a new computer. What now?</b></summary><br>Click <code>Start group over…</code> on the one you kept and connect the new computer.</details>

---

[All releases](https://github.com/davifreire87/copypaste-app/releases) · [Licenses of the libraries used](LICENCAS-DE-TERCEIROS.txt)

<sub>Mac is a trademark of Apple Inc. Windows is a trademark of Microsoft. copypaste is not affiliated with either.</sub>
