# Noto Home Bridge

## Install and pair

1. In Home Assistant, open **Settings → Apps → Install app** (called **Add-ons → Add-on Store** in older versions). In the menu, open **Repositories** and add `https://github.com/Pivot-Studio-AI/noto-home-addons`.
2. Install **Noto Home Bridge**.
3. In Noto, open **Settings → Home → Connect Home Assistant**. This Noto menu path is provisional. Request a pairing code when you're ready to start the bridge.
4. Paste the code into **Pairing code** in the add-on's **Configuration** tab. Save the settings and start the add-on.
5. Open the **Log** tab. A successful start shows “Paired with Noto” and then “connected to Noto.” Once paired, clear the code from Configuration. The bridge keeps its credential across restarts.

## Choose what Ava can control

In Home Assistant, open **Settings → Voice assistants → Expose** and choose the entities to share with voice assistants. Ava can only see and control exposed entities and refuses requests for non-exposed entities. Noto asks for confirmation before acting on locks, alarm panels, valves, sirens, and garage, gate, or door covers.

Exposed devices from the Template and Universal integrations appear in Noto, along with exposed scripts, scenes and automations. You can't control them through Noto yet because the bridge can't verify what they act on.

Switch as X devices can be controlled. The bridge reads which switch the device wraps from Home Assistant and allows control when that switch is exposed too, or when Home Assistant hid it for the wrapper (its default when you create one). If the switch belongs to a group, or you hid or unexposed it yourself, the device shows as not controllable. A device that wraps a switch group is controllable only when the group and every switch in it are exposed. A wrapped switch that controls a lock, alarm, garage or gate needs confirmation in Noto.

## Disconnect or reconnect

Revoke the bridge in Noto's Home settings. The add-on forgets its credential and shows “Disconnected, re-pair.” Request a fresh code in Noto, paste it into **Pairing code**, save, and restart the add-on. Re-pairing issues a new credential.

## Troubleshooting

Pairing messages in the **Log** tab start with `[ava-bridge pairing]`. The pairing code is never logged.

| Log message (starts with) | What to do |
| --- | --- |
| Waiting for a pairing code. | Request a code in Noto, paste it into **Pairing code**, save, and restart the add-on. |
| Pairing with Noto using the configured pairing code. | Pairing is in progress. Wait for the next message. |
| Paired with Noto (household …, bridge …). | Pairing worked. Clear the code from Configuration. “connected to Noto.” follows. |
| Pairing failed: Pairing code is invalid, expired or already used. … | Request a fresh code in Noto (codes last ten minutes and work once), paste it, save, and restart the add-on. |
| Pairing failed: Noto rejected the pairing request. … | Check that the code was copied whole, then try a fresh code and restart the add-on. |
| Pairing failed: Noto did not accept the pairing request. … | Check that Home Assistant can reach `https://api.asknoto.app`, then try a fresh code and restart the add-on. |
| Pairing failed: Could not exchange or save the pairing credential. … | Check the network as above and that the add-on has free disk space, then try a fresh code and restart the add-on. |
| Pairing failed: … Retrying in …s. | Noto is busy or Home Assistant is still starting. The add-on retries on its own. |
| Already paired; the configured pairing code is not used. | Nothing is wrong. Clear the code from Configuration. |
| Noto revoked this bridge. … | The bridge was disconnected in Noto. Re-pair with a fresh code as described above. |

- Pairing codes have eight symbols, displayed as `XXXX-XXXX`. Noto ignores case, spaces, and hyphens. A code expires after ten minutes and can be used once.
- If the bridge connects but devices are missing, check the voice assistant exposure list. Update Home Assistant if your version lacks exposure list support.
- If pairing or connection fails, check that Home Assistant can reach `https://api.asknoto.app` over HTTPS and WebSockets.
