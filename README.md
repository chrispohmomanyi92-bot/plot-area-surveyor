# Plot Area Surveyor — how to use

## Install the Android app (APK)
1. On your phone, open GitHub, go to this repository, tap **Releases**, open the newest release and download the `PlotAreaSurveyor-….apk` file.
2. Open the downloaded file. If the phone says installs from this source are blocked, tap **Settings**, turn on **Allow from this source**, then go back.
3. Tap **Install**, then **Open**. The app works fully offline.
4. The first time you press **Use GPS position**, tap **Allow** for location. Turn on the phone's Location (GPS) too.
5. Exported CSV and PNG files go to **Downloads/PlotArea** on the phone.
6. To update later, install a newer APK over the old one; your saved plots stay.

A new APK is built automatically by GitHub Actions every time the code changes (see `.github/workflows/build-apk.yml` and the `android/` folder).

## Put it on your phone (works offline)
**Option A — simplest (no internet needed after copying):**
1. Copy `index.html` to your phone (WhatsApp it to yourself, USB, or Google Drive "download").
2. Open it with Chrome (Android) or Safari (iPhone). Everything runs inside the file; no internet needed.
3. Your plots are saved in that browser on that phone.

**Option B — install as an app with a home-screen icon:**
1. Upload the whole folder (`index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`) to any free static host, e.g. Netlify Drop (drag the folder onto app.netlify.com/drop) or GitHub Pages.
2. Open the link once on your phone while online, then use the browser menu → **Add to Home screen / Install app**.
3. After that it opens and works fully offline, and GPS works because the page is served over https.

## Using it
1. **Working grid:** choose the datum (WGS 84 for GPS/phone readings, Arc 1960 for old Tanzanian survey plans), UTM zone (36 or 37 for most of Tanzania) and South.
2. **Add points** in order around the boundary, as decimal degrees, degrees-minutes-seconds (e.g. `3 23 12.84 S`), or easting/northing. Or press **Use GPS position** while standing on a beacon: it averages up to 30 fixes; press it again to stop early and use the average, then press Add point.
3. **Import:** paste lines like `BP1, 243512.30, 9625321.75` or `A, -3.3869, 36.683`, or load a .csv/.txt file.
4. The **drawing** shows the boundary with side lengths, bearings and (optional) interior angles. Drag to pan, pinch/scroll to zoom.
5. **Enclosed area** shows m², hectares, acres and other units, the perimeter, and a table of sides. **Area converter** converts any value between units.
6. Tap a point row to edit it; use ↑ ↓ to reorder; ✕ to delete. Use **New plot** to keep several plots.
7. Export: CSV of points, PNG of the drawing, or copy a text report.

## Notes on accuracy
- Area is computed on the UTM grid and corrected by the scale factor to true ground (ellipsoid) area. "Grid area" is the plain plane area as shown on a UTM plan.
- Lengths are ground distances; bearings are grid bearings from grid north.
- Phone GPS is typically ±3–5 m, so for a small plot the area from phone GPS can be off by several percent. Use beacon coordinates from a survey plan where you have them.
