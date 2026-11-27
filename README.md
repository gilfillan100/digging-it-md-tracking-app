# Digging It – metal detecting finds tracker

A phone-friendly web app (PWA) for recording detecting sessions. No server, no account: everything is stored on your device.

## Features
- Activities: Start / Pause / Resume / Stop with time, distance and find count
- Finds: type, description, depth, size, weight, target ID, period, material, notes, up to 3 photos, Gallery
- Zones: draw several named, coloured zones; choose a detection zone and get a vibration alert if you leave it; import / export KML
- Maps: satellite (Esri), OpenStreetMap, topographic, historic OS 1:10,560 (National Library of Scotland), Environment Agency LiDAR overlay (England), finds heatmap
- UK extras: OS grid reference display, feet/metres, track colour and width
- Offline: installable app that works with no signal; save map areas for offline use
- Backup: copy / restore all data from Sync; export CSV and GPX

## Put it on GitHub Pages
1. Create a new repository on GitHub (public or private with Pages enabled).
2. Upload every file in this folder to the root of the repository: `index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`, `README.md`.
3. Settings > Pages > Build and deployment > Deploy from a branch > `main` / `(root)` > Save.
4. After a minute your app is at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.
5. Open that link on your phone **while online**, allow location, then use the browser menu > Add to Home screen. Open it once from the home screen so it caches for offline use.

Geolocation and offline mode need HTTPS, which GitHub Pages provides.

## Using offline
- Open Layers (on the map) > Save map area offline while on wifi. Zoom in to the field first for a smaller download.
- OpenStreetMap and topo tiles are not bulk-downloaded because their servers do not allow it. Use Satellite, Historic OS or LiDAR for offline areas.
- Photos are stored in the browser database on the phone. The Sync backup copies finds, zones and activities but not photos.

## Map data and licences (please check before sharing publicly)
- Esri World Imagery: check Esri's terms for your use. For a public or commercial app use your own API key or provider.
- OpenStreetMap: tile usage policy applies, light personal use only. OpenTopoMap likewise.
- National Library of Scotland historic maps: credit "National Library of Scotland".
- LiDAR: Environment Agency, Open Government Licence. Covers England only.
- Always follow permission, the Treasure Act and local rules when detecting.

## Not included
Group mode, detector Bluetooth sync, merging activities and editing track points.
