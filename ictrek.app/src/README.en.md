# V-Burst VOS App

During upgrades, keep app storage and select `amd-cpu` for `amd` or `arm-cpu` for `arm`. Supply the new `profiles` explicitly when using the VOS API. Select the matching old Profile on rollback. Application APIs stay the same.

In VOS, open **Application Management → App Drawer → V-Burst → API Guide**.

V-Burst provides a web UI for aria2 download task management.

## Access

After installation, open it from the platform sidebar. VOS proxies the page through:

```text
/app/com.ictrek.motrix-next/
```

The app does not require a host port mapping.

## Persistence

The install form selects one public V-Burst root:

```text
${MOTRIX_SHARED_PATH:-/data/vos_workspace/motrix}
```

Downloads and aria2 session state are stored in its `downloads/` subdirectory. The container path is `/downloads`, and the aria2 session file is `/downloads/.aria2/aria2.session`. `MOTRIX_SHARED_PATH` declares the `com.ictrek.download.storage` sharing hint, so other apps declaring the same hint can select this public directory.

On VOS with Traefik v3, opening the app root directly in a browser redirects to its VOS page. Embedded pages and API requests use their existing routes.

## Offline startup and storage

Offline startup requires cached images for the selected platform and the original writable storage. The app recreates its temporary runtime directory. Keep the hidden .vos-volume-id file with the data. If the log shows VOS storage not ready, restore the original mount and marker before enabling the app again. Online features still require connectivity. APIs, ports and authentication are unchanged. Ensure the selected shared directory contains the downloads subdirectory. If the first start left only an empty .vos-volume-id in the data directory and no separate verification file, the app recovers on the next start. If other data accompanies an empty marker or the files disagree, check the original volume and keep both files intact.
