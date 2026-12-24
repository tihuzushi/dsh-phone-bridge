English | [中文](README.md)

# DSH Phone Bridge

Use the **DeepSeek Harness** running on your computer from your phone. The phone renders the screen and sends input; model calls, file access and shell commands run on the computer.

Phone and computer connect over a Tailscale tailnet: a phone on 4G/5G and a computer at home work as long as both are signed in to the same Tailscale account, across cities and carriers. Each side runs a `tsnet` userspace node, so neither the computer nor the phone needs a separate Tailscale installation.

## Operating model

| Item | Description |
|---|---|
| Where DSH runs | On the computer. The phone opens that computer's DSH UI. |
| Where data lives | Sessions, workspaces, plugins and API keys stay on the computer; no copy is kept on the phone |
| Where compute happens | Model calls, file access and shell commands run on the computer |
| Prerequisite | The computer is online and its built-in node is signed in to the tailnet |
| Remote use | 4G/5G, across cities and carriers; the same Wi-Fi is not required |
| Server | The project runs no self-hosted server; the connection is established between the two tailnet nodes |

Topology: the two ends try a peer-to-peer connection first. When a direct path is unavailable, Tailscale's DERP relay forwards the encrypted traffic and sees ciphertext only.

## Two repositories

| Repository | Contents |
|---|---|
| **[tihuzushi/dsh-phone-bridge](https://github.com/tihuzushi/dsh-phone-bridge)** (this repository) | The **plugin** installed into DSH on the computer: bridge service, mobile UI, pairing code and port settings, built-in tailnet node |
| **[tihuzushi/dsh-phone-bridge-app](https://github.com/tihuzushi/dsh-phone-bridge-app)** | The **Android client** (APK): embedded `tsnet` node, offline UI, connection settings, update check |

📦 Phone APK

- **Short link (always the newest build)**: <https://www.hanhaichem.cn/dsh.apk>
- Direct link for the current version (2.4.6): <https://www.hanhaichem.cn/wp-content/uploads/2026/11/DSH-Phone-Bridge-2.4.6.apk>
- GitHub Releases: <https://github.com/tihuzushi/dsh-phone-bridge-app/releases/latest>

🎬 Author's Bilibili page

<https://space.bilibili.com/157183587>

---

## Deployment

> UI labels are quoted in English below. The desktop DSH window follows its own language setting; the phone app's offline UI can be switched under **General → Language**.

### Step 0: Prerequisites

| Requirement | Notes |
|---|---|
| A Windows computer | DeepSeek Harness installed and its UI opens normally |
| An Android phone | Android 8.0 (API 26) or later |
| A Tailscale account | The free plan is enough; sign up at <https://login.tailscale.com/start> |

### Step 1: Install the plugin on the computer

1. In DSH open **Settings → Plugins → Add plugin**.
2. Enter the repository address in the field:

   ```
   https://github.com/tihuzushi/dsh-phone-bridge
   ```

3. **Restart DSH** after installing.

### Step 2: Sign in the built-in node

1. Open **Settings → DSH Phone Assistant** and check that the status reads **Running** (green dot).
2. Find the **Built-in Tailscale** card. On first use it reads **Waiting for sign-in**; click **Open sign-in link**.
3. Sign in to your Tailscale account in the browser.
4. The card switches to **Connected** and shows **Device** and **Address** (for example `dsh-bridge` / `100.x.y.z`). The default device name is `dsh-bridge`; when that name already exists in the account, Tailscale assigns a suffixed name.
5. The login is stored on disk (`~/.dsh/tailnet`) and survives a computer or DSH restart.

### Step 3: Note the pairing code

The **Pairing** card shows a 6-digit **pairing code**; click **Copy** to copy it. **Regenerate pairing code** issues a new one, which the phone then has to use.

### Step 4: Install the app on the phone

1. Download the APK from the [short link](https://www.hanhaichem.cn/dsh.apk) (always the newest build) or [GitHub Releases](https://github.com/tihuzushi/dsh-phone-bridge-app/releases/latest).
2. Open the file on the phone and allow **Install unknown apps** (the APK is signed with the project's fixed key and is not published on an app store).

### Step 5: Sign the phone in to Tailscale

1. Open the app. While unconnected it shows the offline UI.
2. Tap **Connection settings** on the offline home screen to open the settings sheet, then choose the **Connection settings** tab.
3. Tap **Sign in to Tailscale**, sign in to **the same** Tailscale account in the browser, then return to the app.
4. Wait for the **Tailscale status** to read **Connected**.

### Step 6: Pick the computer and pair

1. Select your computer in **Devices**. The list comes from your tailnet.
2. Enter the 6-digit pairing code from Step 3.
3. Tap **Save and connect**.

Once connected the DSH UI opens inside the app; the mobile layout is injected by this plugin.

### Alternative: direct connection on the same LAN

When phone and computer share a Wi-Fi network, the connection can bypass the tailnet:

1. In the **Connection settings** panel, switch the connection method to **Direct LAN**.
2. Enter `computer-IP:8765` (port 8765 by default; it can be changed on the computer's settings page).
3. Enter the pairing code and tap **Save and connect**.

This path requires a Windows firewall inbound rule for port 8765. Traffic that arrives over the tailnet is forwarded by the node process to a loopback port, so no inbound rule is involved.

### Troubleshooting

| Symptom | Action |
|---|---|
| The settings page shows **Not running** | The plugin did not start: restart DSH. If it persists, check whether port 8765 is taken by another program; the **Port** card can change the port or enable **Switch port automatically when occupied** |
| Built-in Tailscale stays on **Waiting for sign-in** | Click **Open sign-in link** and complete the browser sign-in once |
| Built-in Tailscale reads **Built-in node not found** | The package is incomplete (`native/win32-x64/dsh-tsnet.exe` is missing); reinstall the plugin |
| The device list is empty | Tailscale is not signed in on the phone, or the computer's built-in node is not connected |
| The page opens but a conversation stays on **Reconnecting** | The live channel is not established. Check that the plugin is version **0.4.17** or newer (that version fixed the WebSocket upgrade on the tailnet ingress), then restart DSH |
| The phone reports **Too many pairing attempts** | The pairing code differs from the computer's. Use the code currently shown on the computer's settings page; a wrong code only lengthens the retry interval (3–15 seconds), and the correct one always goes through |
| Switched computers or reinstalled the plugin | A new pairing code is generated; pair again with it |

---

## Components and data flow

| Part | Role |
|---|---|
| **Host side** (`lib/index.js`) | Listens on `0.0.0.0:8765` by default, provides the pairing entry point, forwards HTTP and WebSocket upgrades to DSH's own loopback web service with a locally issued session cookie, and runs and supervises the built-in tailnet node |
| **Client side** (`lib/client.js`) | Injects the mobile shell when the phone opens a page: drawer navigation, top-bar menu, inline buttons in panel titles, file download and preview, appearance and font settings, and a **Connection settings** tab in the settings sheet |
| **Built-in node** (`native/win32-x64/dsh-tsnet.exe`) | A userspace tailnet node built on `tailscale.com/tsnet`; it listens on the bridge port inside the tailnet and forwards connections to the local loopback ingress |

Data flow:

1. The phone app signs in to the tailnet with its embedded `tsnet` node and reads the device list from the account.
2. The app opens a local loopback HTTP proxy for the selected computer and sends requests over the tailnet to port 8765 on that computer.
3. The computer's built-in node accepts the connection and forwards it to `127.0.0.1:<main port + 1>` (8766 by default).
4. The plugin serves `0.0.0.0:<main port>` (LAN) and that loopback ingress (tailnet) with the same logic: pairing, file download, HTTP and WebSocket forwarding.
5. The plugin forwards requests to DSH's loopback web service (port detected automatically) and attaches a locally issued session cookie.
6. The first pairing request goes to `/pair?code=<6 digits>`: a correct code returns 302 and sets the `dsh_phone` cookie, a wrong code returns 403, and rapid retries return 429 with `Retry-After`.

DSH's web service listens on `127.0.0.1`, so only local processes can reach it. The plugin provides one entry on the LAN and one inside the tailnet, and forwards requests to that service.

## Settings page

**Settings → DSH Phone Assistant** contains:

- **Pairing**: pairing code, pairing page address, `Regenerate pairing code`, `Pairing retry throttle` toggle
- **Service**: listen address, upstream DSH address
- **Port**: current port, new port, `Switch port automatically when occupied`, `Apply`
- **Built-in Tailscale**: node status (Connected / Waiting for sign-in / Starting / Built-in node not found), device name, tailnet address; an `Open sign-in link` button appears while waiting for sign-in
- **App client**: download entry for the phone APK, linking to the app repository's Releases
- **Version**: current plugin version, `Check for updates`

The pairing page is served at `http://127.0.0.1:<port>/_dsh-phone`, is reachable from the local machine only, and shows the current pairing code and device name.

## Pairing code and retry throttle

- The pairing code is 6 digits and is stored in `~/.dsh/phone-bridge.json`.
- A wrong code only lengthens the next retry interval: it starts at 3 seconds, doubles each time and caps at 15 seconds. The correct code always succeeds and nothing is locked out.
- The settings page can turn **Pairing retry throttle** off (the phone may then retry freely) or issue a new code with **Regenerate pairing code** (this also clears the throttle records).
- The phone retries automatically at those intervals; its error pages describe the state (403 wrong code / 429 too many attempts).

## Updating the plugin

**Settings → DSH Phone Assistant → Version → Check for updates**:

- Reads the newest commit on the `main` branch, then reads `package.json` at that commit's sha and compares versions. Fetching files by sha prevents the CDN cache from mixing files from different commits.
- When a newer version exists, a dialog shows both version numbers. **Update now** overwrites `package.json`, `lib/`, `cordis.patch.yml`, `README.md` and `LICENSE` in the installed directory; files are backed up to the system temp directory first and restored on failure.
- The dialog then asks for a restart. The new code runs after one DSH restart.

## Built-in Tailscale node

- The executable is `native/win32-x64/dsh-tsnet.exe`, built from `tailscale.com/tsnet`. It runs in userspace and needs no administrator rights, system VPN adapter or routing changes.
- The node source is `native/tsnet-forwarder/main.go`; `native/build-tsnet-forwarder.ps1` builds it (it needs a Go toolchain and a Tailscale source tree).
- The plugin starts it together with DSH and restarts it after an exit: retries at 3, 5, 8, 12, 20 and 30 seconds, then every 30 seconds.
- It listens on the bridge port inside the tailnet and forwards connections to `127.0.0.1:<main port + 1>`; its state is read from `/status` on `127.0.0.1:<main port + 2>`.
- The login is stored in `~/.dsh/tailnet`; one sign-in from the settings card is enough for later runs.
- The native node currently ships for Windows x64. When the file is absent, the plugin falls back to the address provided by a system Tailscale installation; the settings card is then titled **Tailscale** and reports that installation's state.

## Configuration

State file: `~/.dsh/phone-bridge.json`

```json
{
  "port": 8765,
  "autoPort": true,
  "throttle": true,
  "host": "0.0.0.0",
  "pairingCode": "123456",
  "runtimePort": 8765
}
```

- `port`: preferred listen port; with `autoPort` set to `true` the plugin moves to the next free port when it is taken.
- `throttle`: pairing retry throttle toggle.
- `host`: listen address, `0.0.0.0` by default.
- `pairingCode`: the 6-digit pairing code.
- `runtimePort`: the port the current process actually uses (written by the plugin).

Diagnostics file: `~/.dsh/phone-bridge-status.json`, which records the listen stage, errors and the pairing code. It is the first place to look when the service does not come up.

## Firewall

A direct LAN connection needs an inbound rule. On first run Windows shows a firewall prompt; choose **Private networks** and allow access. When no prompt appears and the LAN connection fails, check port 8765 in the inbound rules.

## Uninstall

1. DSH → **Plugins** → **Installed plugins** → `dsh-phone-bridge` → **Uninstall**.
2. Restart DSH.

To remove configuration and the tailnet login as well, delete `~/.dsh/phone-bridge.json`, `~/.dsh/phone-bridge-status.json` and `~/.dsh/tailnet`.

## Related repositories

- **[tihuzushi/dsh-phone-bridge](https://github.com/tihuzushi/dsh-phone-bridge)** — this repository: the DSH plugin for the computer
- **[tihuzushi/dsh-phone-bridge-app](https://github.com/tihuzushi/dsh-phone-bridge-app)** — the Android client source code and APK

## License

The plugin code (JavaScript, CSS, build scripts) is released under **MITNC-1.0** (MIT + No Claude); see [LICENSE](LICENSE). MITNC-1.0 adds an exclusion for Anthropic, PBC and its affiliates to the MIT terms and is a source-available license, not OSI-approved; the text in [LICENSE](LICENSE) governs, and the upstream text is at <https://github.com/the-shop/mitnc>.

Commits and releases made before this license change remain under the MIT license.

`native/win32-x64/dsh-tsnet.exe` is compiled from `tailscale.com/tsnet` and used under BSD-3-Clause; copyright belongs to Tailscale Inc. The license text is at <https://github.com/tailscale/tailscale/blob/main/LICENSE>.

DeepSeek Harness itself is released under MIT, and its license is unaffected by this plugin. This plugin runs on top of DSH and calls its plugin API; it copies no DSH source code.

The APK in the Android repository bundles Tailscale binaries; the third-party inventory is in
[dsh-phone-bridge-app/THIRD-PARTY-NOTICES.md](https://github.com/tihuzushi/dsh-phone-bridge-app/blob/main/THIRD-PARTY-NOTICES.md).

---

## Author

Bilibili page

<https://space.bilibili.com/157183587>
