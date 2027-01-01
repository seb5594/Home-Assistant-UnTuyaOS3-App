# Changelog

## 2027.1.1

- Rebuild on the personal Home Assistant Python 3.14 base release 2026.12.0 (Alpine 3.25), keeping the existing architecture support and application configuration.

## 2026.11.26

- The WiFi App Helper is now found by its Home Assistant host name (`4c7fee11-wifi-helper`, configurable as *WiFi App Helper host*). The pairing secret and its generator are gone; update the helper to a release with protocol 4 first.
- Pin SDK 2.0.0 (wire protocol 4).

## 1.0.5

- Add a few fitting emojis to the Web UI's section labels, buttons and footer links, and to the
  READMEs, the app store summary and the setup/usage guide, for quicker visual scanning.

## 1.0.4

- Update UnTuyaOS3 to v1.0.2 (`14b56c3`). [Upstream changes](https://github.com/tuya-cloudcutter/UnTuyaOS3/compare/2111458...14b56c3).

## 1.0.3

- Add the centered developer credit, app catalog link and support footer.

## 1.0.2

- Update the pinned Home Assistant Python base image to Python 3.14 and regenerate the build context from project.json.

## 1.0.1

- Publish the standalone UnTuyaOS3 app as a new release without changing the historical 1.0.0 tag.
- Update setup instructions and the Web UI to the companion app's new name, WiFi App Helper.
- Preserve the existing radio isolation, pairing configuration, protocol 3 and flashing workflow.

## 1.0.0 — standalone app

- Restore the UnTuyaOS3-only repository and requested 1.0.0 app version.
- Move the general WiFi App Helper and Tuya Breaker into their own repositories and independent release cycles.
- Use a pinned, checksum-recorded helper SDK and generic private IPC directory, preserving protocol 3 and radio safety checks.
- Preserve the established interactive script, logs, firmware library, association/DHCP handling and cleanup.
- Document the explicit helper migration and Home Assistant's lack of automatic version downgrades.
- Preserve the historical v1.0.0 tag and release assets; use the current source/catalog for this standalone snapshot.
