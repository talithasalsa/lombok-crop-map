# Lombok Crop Explorer

Responsive web app for exploring crop distribution and cultivation periods by kecamatan.

## 1. Add your data files

Copy your existing datasets into `data/` using these exact filenames:

- `lombok_kecamatan.geojson`
- `crops.csv`
- `crop_cultivation.csv`

Required GeoJSON properties: `kode_kec`, `kecamatan`; `kab_kota` is preferred for the administrative-area label.

Required CSV columns:
- `crops.csv`: `crop_name` (and optionally `crop_category`)
- `crop_cultivation.csv`: `kode_kec`, `crop_name`, `start_month`, `end_month`

Month numbers must be integers from 1 to 12. A start month greater than the end month is treated as a period crossing the year boundary (e.g. 12 to 4 means December through April).

## 2. Run locally

From this folder, run:

```bash
python -m http.server 8000
```

Open http://localhost:8000. Do not open `index.html` by double-clicking; the browser needs a local server to fetch the data files.

## 3. Publish on GitHub Pages

Upload the project files and all three data files to the repository's `main` branch. Then open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/(root)`, and save.

For `talithasalsa/lombok-crop-map`, the expected public URL is:

https://talithasalsa.github.io/lombok-crop-map/

## Notes

- Leaflet and Papa Parse are loaded from public CDNs. Internet access is required.
- The map uses Esri World Light Gray tiles.
- Selecting a kecamatan isolates its polygon and displays its crop calendar. Changing the crop returns to the full Lombok distribution map.
- “No record” does not prove a crop is absent. Cultivation periods reflect the supplied dataset.
