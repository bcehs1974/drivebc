# BCEHS DriveBC Camera Wall - CSV Version

This GitHub Pages package displays any DriveBC camera from the included `webcams.csv` file.

## Files

Upload these two files to your GitHub repository:

- `index.html`
- `webcams.csv`

They must be in the same folder.

## GitHub Pages URL format

After enabling GitHub Pages, use this format in PiSignage:

```text
https://YOUR-USERNAME.github.io/YOUR-REPO/?camera=777
```

Examples:

```text
https://YOUR-USERNAME.github.io/YOUR-REPO/?camera=777
https://YOUR-USERNAME.github.io/YOUR-REPO/?camera=77
https://YOUR-USERNAME.github.io/YOUR-REPO/?camera=6
```

## What the page does

For the selected camera ID, the page automatically:

- Finds the camera row in `webcams.csv`
- Loads the DriveBC camera image from the CSV image URL
- Displays the camera name, highway, location, and direction
- Pulls nearby active DriveBC/Open511 events within 100 km
- Pulls current local weather from Open-Meteo
- Uses large BCEHS-style overlays for a 55-inch TV viewed from about 30 feet away

## PiSignage use

Create one web asset per camera URL, then add those web assets to your PiSignage playlists.

For example, a Sicamous/Revelstoke playlist might include:

```text
https://YOUR-USERNAME.github.io/YOUR-REPO/?camera=777
https://YOUR-USERNAME.github.io/YOUR-REPO/?camera=778
https://YOUR-USERNAME.github.io/YOUR-REPO/?camera=779
```

## Updating cameras

When DriveBC updates the camera dataset, replace `webcams.csv` with the newer CSV using the same filename.
