# Noto Home Bridge

## Install and pair

1. In Home Assistant, open **Settings → Apps → Install app** (called **Add-ons → Add-on Store** in older versions). In the menu, open **Repositories** and add `https://github.com/Pivot-Studio-AI/noto-home-addons`.
2. Install and start **Noto Home Bridge**.
3. Select **Open Web UI** on the add-on or **Connect to Noto** in the Home Assistant sidebar. Select **Connect to Noto** on the page.
4. The page shows an eight-character code and an **Open Noto** link. Open the link, enter the displayed code, and approve the request in Noto only if you started it here.
5. The page changes to **Connected to Noto** after approval. The bridge keeps its credential across restarts.

If the page is unavailable, you can still request a pairing code in Noto under **Home tab → Connect Home Assistant**, paste it into **Pairing code** in the add-on’s **Configuration** tab, then save and restart the add-on. Clear that configured code after pairing.

## Choose what Ava can control

After pairing, open the **Home** tab in Noto and choose which Home Assistant devices Ava can use. Until the bridge receives a device selection, it uses Home Assistant’s **Expose** settings. Noto asks for confirmation before acting on locks, alarm panels, valves, sirens, and garage, gate, or door covers.

Template and Universal devices, scripts, scenes, and automations can appear in the device list. The bridge blocks their actions because it cannot verify their targets. For a Switch as X device, also select its underlying switch. If that switch is a group, select the group and all its members.

## Disconnect or reconnect

Revoke the bridge in Noto's Home settings. The add-on forgets its credential and shows “Disconnected, re-pair.” Open the **Connect to Noto** page and start a new request. Re-pairing issues a new credential.

## Troubleshooting

Pairing messages in the **Log** tab start with `[ava-bridge pairing]`. The pairing code is never logged.

| Log message (starts with) | What to do |
| --- | --- |
| Waiting for pairing. | Open **Connect to Noto** from the add-on or the sidebar. |
| Waiting for approval in Noto. | Enter the code shown on the page in Noto and approve the request. |
| Pairing request expired. / Pairing request was denied in Noto. | Select **Try again** on the page to start a new request. |
| Noto is rate limiting pairing. | Wait for **Try again** to become available. |
| Waiting for a pairing code. | Request a code in Noto, paste it into **Pairing code**, save, and restart the add-on. |
| Pairing with Noto using the configured pairing code. | Pairing is in progress. Wait for the next message. |
| Paired with Noto | Pairing worked. If you used the fallback, clear the code from Configuration. “connected to Noto.” follows. |
| Pairing failed: Pairing code is invalid, expired or already used. … | Request a fresh code in Noto (codes last ten minutes and work once), paste it, save, and restart the add-on. |
| Pairing failed: Noto rejected the pairing request. … | Check that the code was copied whole, then try a fresh code and restart the add-on. |
| Pairing failed: Noto did not accept the pairing request. … | Check that Home Assistant can reach `https://api.asknoto.app`, then try a fresh code and restart the add-on. |
| Pairing failed: Could not exchange or save the pairing credential. … | Check the network as above and that the add-on has free disk space, then try a fresh code and restart the add-on. |
| Pairing failed: … Retrying in …s. | Noto is busy or Home Assistant is still starting. The add-on retries on its own. |
| Already paired; the configured pairing code is not used. | Nothing is wrong. Clear the code from Configuration. |
| Noto revoked this bridge. … | The bridge was disconnected in Noto. Open **Connect to Noto** to pair again. |

- Pairing codes have eight symbols, displayed as `XXXX-XXXX`. Noto ignores case, spaces, and hyphens. A code expires after ten minutes and can be used once.
- If the bridge connects but devices are missing, check the selected devices in Noto’s **Home** tab.
- If pairing or connection fails, check that Home Assistant can reach `https://api.asknoto.app` over HTTPS and WebSockets.
