# Connect RuStudio (Android) to Claude with MCP, using a Windows PC

## How it works

    Claude (cloud) -> Cloudflare Tunnel -> Windows PC -> adb (USB or Wi-Fi) -> RuStudio on the phone

- **RuStudio** runs an MCP server (Streamable HTTP) on the phone.
- **Windows is the bridge.** `adb forward` connects a PC port to the phone port.
- **cloudflared** gives that PC port a public HTTPS link, because Claude cannot reach `127.0.0.1` on your PC.

**Your port, token, IP address and link are different from other people's.** Replace every `<...>` below.

> **Security:** anyone with your link and token can control your project, including running Luau. Never post your token. Close the tunnel when you are done.

## You need
- A Windows PC and an Android phone with RuStudio
- A Claude account (the Free plan allows one custom connector)

## 1. Download platform-tools (adb)
Paste this link into your browser; the download starts:
https://dl.google.com/android/repository/platform-tools-latest-windows.zip

Open the ZIP (WinRAR here) and click **Extract To**.

![Extract To](images/01-extract-to.png)

Set the destination to `C:\Users\<YourName>\Downloads`, then click **OK**. (The screenshot shows the default path before changing it.)

![Extraction path](images/02-extract-path.png)

You should now have a `platform-tools` folder.

![Folder](images/03-folder.png)
![Path](images/04-path.png)

Open the folder (you will see `adb`). Press **Ctrl+L**, type `cmd`, press **Enter**.

![Open CMD](images/05-open-cmd.png)

*No more pictures for the setup steps (the author got lazy).*

## 2. Find your port and token
In RuStudio, tap **MCP** in the top bar.
- The status line shows the address, for example `Listening on 127.0.0.1:44755`. The number after `:` is your **PORT**.
- Get your **token** from the same MCP panel.

![MCP panel](images/06-mcp-panel.jpg)

## 3. Connect the phone (choose A or B)

First enable **Developer options**: Settings > About phone > tap **Build number** 7 times (names differ between phones).

### A. USB cable
1. In Developer options, turn on **USB debugging**.
2. Plug the phone into the PC and tap **Allow** on the phone.
3. Run:

       adb devices
       adb -d forward tcp:<PORT> tcp:<PORT>

### B. Wi-Fi (Wireless debugging, Android 11 or newer)
1. Connect phone and PC to the same Wi-Fi.
2. In Developer options, turn on **Wireless debugging**.
3. Tap **Pair device with pairing code**. Keep that screen open.
4. Use the IP, port and code shown in that popup:

       adb pair <IP>:<PAIRING_PORT>

   Type the 6-digit code when asked.
5. Go back to the main Wireless debugging screen. It shows a **different** port:

       adb connect <IP>:<CONNECT_PORT>
       adb devices
       adb forward tcp:<PORT> tcp:<PORT>

`adb devices` must show `device`. If it shows more than one, use `adb -s <NAME_FROM_LIST> forward tcp:<PORT> tcp:<PORT>`.

## 4. Test the MCP server
Keep RuStudio open and visible, then run:

    curl -i -X POST http://127.0.0.1:<PORT>/mcp -H "Authorization: Bearer <TOKEN>" -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" -d "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"initialize\",\"params\":{\"protocolVersion\":\"2025-03-26\",\"capabilities\":{},\"clientInfo\":{\"name\":\"test\",\"version\":\"1.0\"}}}"

- `200 OK`: working
- `401 Unauthorized`: token missing or wrong

## 5. Create the public link
Install cloudflared once:

    winget install --id Cloudflare.cloudflared

Close CMD, open it again, then run:

    cloudflared tunnel --url http://127.0.0.1:<PORT> --http-host-header 127.0.0.1:<PORT>

**Where is the link?** Look in the CMD output for the box that says `Your quick Tunnel has been created!`. Under it is a link like:

    https://random-words-here.trycloudflare.com

Your connector URL is that link **plus `/mcp`**:

    https://random-words-here.trycloudflare.com/mcp

The text stops after `Registered tunnel connection`. That is normal. **Do not close the window.**

## 6. Add it to Claude
1. Open https://claude.ai/customize/connectors and add a custom connector.
2. **URL:** your link ending in `/mcp`
3. **Sign-in method:** API key
4. **Send as:** Authorization: Bearer
5. **Key:** your RuStudio token only (without the word `Bearer`)
6. Click **Add**. In a new chat, press **+ > Connectors** and turn it on.

Try: `Check the Workspace, then build a simple house as one Model with all parts anchored. Do not change existing objects.`

**"Local MCP servers" in Claude Desktop stays empty. This is normal.** That list is only for servers set in the desktop config file. This method uses a custom (web) connector, which still works.

## What happens if Windows shuts down?
Sleep or shutdown stops `cloudflared` and the adb connection, so Claude can no longer reach RuStudio. Closing the CMD window running cloudflared also cuts it. Changes you made stay only as long as RuStudio keeps them, so **save your project**.

## Turn it on again
1. Open RuStudio and check the port and token.
2. Open CMD in `platform-tools`.
3. USB: plug in, then `adb -d forward tcp:<PORT> tcp:<PORT>`.
   Wi-Fi: `adb connect <IP>:<CONNECT_PORT>` (the port may have changed; pair again if asked), then `adb forward tcp:<PORT> tcp:<PORT>`.
4. Run the `cloudflared tunnel` command again.
5. The link is **new**. Remove the old connector and add it again with the new link + `/mcp`.

## Problems
| Problem | Fix |
|---|---|
| `adb` is not recognized | Open CMD inside `platform-tools` |
| `cloudflared` is not recognized | Install it, then open a new CMD |
| `unauthorized` in `adb devices` | Tap Allow on the phone |
| `401` | Copy the token again |
| "Rustudio is backgrounded" | Bring RuStudio to the screen |
| Claude cannot connect | Check the tunnel window, `adb devices`, and the `/mcp` ending |

Quick Tunnels are for testing and have no uptime guarantee. Press **Ctrl+C** to close the tunnel.
