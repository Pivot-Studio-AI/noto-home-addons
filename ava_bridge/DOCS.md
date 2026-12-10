# Noto Home Bridge

## Install and pair

1. In Home Assistant, open **Settings → Apps → Install app** (called **Add-ons → Add-on Store** in older versions). In the menu, open **Repositories** and add `https://github.com/Pivot-Studio-AI/noto-home-addons`.
2. Install **Noto Home Bridge**.
3. In Noto, open **Settings → Home → Connect Home Assistant**. This Noto menu path is provisional. Request a pairing code when you're ready to start the bridge.
4. Paste the code into **Pairing code** in the add-on's **Configuration** tab. Save the settings and start the add-on.
5. Check the **Logs** tab for “connected.” Once paired, clear the code from Configuration. The bridge keeps its credential across restarts.

## Choose what Ava can control

In Home Assistant, open **Settings → Voice assistants → Expose** and choose the entities to share with voice assistants. Ava can only see and control exposed entities and refuses requests for non-exposed entities. Noto asks for confirmation before acting on locks, alarm panels, valves, sirens, and garage, gate, or door covers.

## Disconnect or reconnect

Revoke the bridge in Noto's Home settings. The add-on forgets its credential and shows “Disconnected, re-pair.” Request a fresh code in Noto, paste it into **Pairing code**, save, and restart the add-on. Re-pairing issues a new credential.

## Troubleshooting

- Pairing codes have eight symbols, displayed as `XXXX-XXXX`. Noto ignores case, spaces, and hyphens. A code expires after ten minutes and can be used once.
- If the bridge connects but devices are missing, check the voice assistant exposure list. Update Home Assistant if your version lacks exposure list support.
- If pairing or connection fails, check that Home Assistant can reach `https://api.asknoto.app` over HTTPS and WebSockets.
