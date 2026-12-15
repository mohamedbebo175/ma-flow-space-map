# MA Flow Space: Flow map

`flow-map.json` tells MA Flow Space the names of Google Flow's buttons, menus and page parts.
The app downloads this file when it opens and once a day, checks it, and uses it. It is data only, never code.

When Google changes Flow:
1. In MA Flow Space, use Help > Capture Flow Page for MA Studio.
2. Fix `flow-map.json` from the capture and raise `version` by 1.
3. Upload the new file here. Every copy of the app picks it up the next time it opens.
