# TG WS Proxy

**TG WS Proxy** is a **local MTProto proxy for Telegram Desktop**. It can speed up Telegram by routing traffic through secure WebSocket connections. Telegram data stays encrypted, and you don’t need to run an external proxy server.

<p align="center">
  <img src="assets/telegram.webp" width="560" alt="Telegram logo on a blue background">
</p>

## Configuring Telegram Desktop

### Automatic setup

Right-click the **TG WS Proxy** icon in the system tray and select **Open in Telegram**. Confirm the connection in Telegram Desktop.

If Telegram doesn’t open the proxy settings, use the connection link instead.

1. Right-click the tray icon and select **Copy Link**.
2. Paste the link into **Saved Messages** in Telegram and send it.
3. Open the link and select **Connect**.

### Manual setup

In Telegram Desktop, go to **Settings → Advanced → Connection type → Proxy**. Select **Add Proxy** and enter the following values.

| Field | Value |
| --- | --- |
| **Type** | MTProto |
| **Server** | `127.0.0.1` or your custom address |
| **Port** | `1443` or your custom port |
| **Secret** | Copy the secret from the TG WS Proxy settings or logs. |

## Tray Menu

Right-click the system tray icon to access these commands.

| Command | Action |
| --- | --- |
| **Open in Telegram** | Open a `tg://proxy` link to configure Telegram Desktop automatically. |
| **Copy Link** | Copy the proxy connection link to the clipboard. |
| **Restart Proxy** | Restart the proxy without closing the application. |
| **Settings…** | Edit the proxy configuration, view the app version, or enable optional update checks on GitHub. |
| **Open Logs** | Open the log file. |
| **Exit** | Stop the proxy and close the application. |

## How It Works

![Telegram Desktop connects to TG WS Proxy at 127.0.0.1:1443. The proxy uses WSS to reach Telegram servers, with TCP as a fallback.](assets/connection-diagram.webp)

1. TG WS Proxy starts a local MTProto proxy on `127.0.0.1:1443` by default.
2. Telegram Desktop sends connections to Telegram IP addresses through the local proxy.
3. The proxy reads the destination data center (DC) ID from the MTProto obfuscation initialization packet.
4. It connects to the corresponding DC over WebSocket with TLS (WSS) using Telegram domains.
5. If the WebSocket request returns an HTTP `302` redirect, the proxy automatically falls back to CfProxy or a direct TCP connection.

## Troubleshooting

> [!IMPORTANT]
> **Photos or videos not loading?**
>
> This can happen on non-Premium accounts. In the proxy settings, find **DC → IP** and try the following steps in order.
>
> 1. Keep only `4:149.154.167.220` in the field and check whether media loads.
> 2. If the issue persists, clear the field completely and try again.
> 3. If neither step works, see `CfProxy.md` in the project documentation for instructions on using your own domain.
