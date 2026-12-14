# Changelog

## 1.4.1

- Camera stills now work for cameras that Home Assistant labels as `image/jpg`, such as the demo camera.

## 1.4.0

- The Home tab in Noto can show a still image from cameras you allow.

## 1.3.0

- Scenes and scripts can be allowed in Noto when the bridge can tell exactly which devices they control; Noto checks each of those devices.

## 1.2.1

- The Log tab records each change to the devices Ava can use: the revision and how many devices are allowed. Device names are never logged.
- Docker installs no longer log a startup warning about the Ava voice contract.

## 1.2.0

- Choose which Home Assistant devices Ava can use in Noto’s Home tab. Paired bridges enforce that selection locally.

## 1.1.0

- Pair directly from **Connect to Noto** in Home Assistant or the opt-in Docker page. Approve the request in Noto and connect without restarting the bridge.
- The configured pairing code still works as a fallback.

## 1.0.3

- The Log tab now shows pairing progress: waiting for a pairing code, pairing, paired, why pairing failed, connected, and when Noto revokes the bridge. The pairing code is never logged.

## 1.0.2

- Pairing works again. Noto's network edge refused the bridge's pairing request, so every pairing attempt failed with “Noto did not accept the pairing request.”

## 1.0.1

- Switch as X devices can be controlled when the switch they wrap is exposed, or was hidden by Home Assistant for the device. A wrapped lock, alarm, garage or gate needs confirmation in Noto.

## 1.0.0

- Initial Noto Home Bridge add-on with Noto pairing and persistent connection state.
