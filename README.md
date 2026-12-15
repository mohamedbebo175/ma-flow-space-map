# MA Flow Space: Flow map and updates

This public repo feeds the MA Flow Space app. It holds data and update packages, not the app's source.

- `flow-map.json`: the names of Google Flow's buttons, menus and page parts. The app downloads it when it opens and once a day, checks it, and uses it. Data only, never code.
- `releases/update.json`: the newest app version. The app compares it with its own version and offers **Update now**.
- `releases/<version>/app-<version>.asar.zip`: the update package (the app's own files, about 4 MB). The app checks its SHA-256 against `update.json` before installing it.

When Google changes Flow:
1. In MA Flow Space, use Help > Capture Flow Page for MA Studio.
2. Fix `flow-map.json` from the capture and raise `version` by 1.
3. Push it here. Every copy of the app picks it up the next time it opens.
