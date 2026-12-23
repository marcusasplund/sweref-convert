# Sweref Convert

Convert batches of coordinates between SWEREF 99, RT90, and WGS84 in your browser. Upload a CSV file, paste coordinates, or enter a URL to a CSV file. Inspect the results in a table or on a map, then download them as CSV.

[Open Sweref Convert](https://pap.as/sweref/).

The interface supports Swedish and English, light and dark themes, and offline use through a service worker. Language and theme choices are saved in the browser.

## Convert coordinates

To convert a file, follow these steps.

1. Select the source coordinate system in **Convert from**.
2. Select the destination coordinate system in **Convert to**.
3. Upload a CSV file, paste its contents, or enter its URL.
4. Use **Map view** to check the coordinate locations.
5. Select **Download results as CSV** to save the converted coordinates.

Input needs a header row and at least two numeric coordinate columns. The converter reads the first two columns, regardless of their names. Blank lines are ignored.

For grid coordinates, the first column is northing and the second is easting, both in metres. For geographic coordinates, the first column is latitude and the second is longitude, both in decimal degrees.

This example uses RT90 2.5 gon V 0:-15.

```csv
x,y
6373105,1316400
6371176,1312784
6371447,1318751
```

[Download the RT90 example file](https://pap.as/sweref/rt90.csv).

Changing either coordinate system recalculates the results from the original input. The table and map initially show at most 100 rows. Use the table's row switch to show all rows. CSV export includes all converted rows and uses semicolons as separators.

## Run locally

Use Node.js 24.15 or later in the 24.x LTS series, or a compatible 26.x release, and npm. Clone the repository and install its locked dependencies.

```bash
git clone https://github.com/marcusasplund/sweref-convert.git
cd sweref-convert
npm ci
npm run start
```

Open the local URL printed by Vite.

## Build for deployment

Run the production build.

```bash
npm run build
```

Vite writes the application and service-worker assets to `dist/`. The build uses `/sweref/` as its base path. To deploy at another path, update the base path in both `vite.config.ts` and the build script in `package.json`.

## Check changes

The project uses TypeScript, ESLint with Perfectionist, and Vitest.

| Command | Purpose |
| --- | --- |
| `npm run test:types` | Check TypeScript types. |
| `npm run lint` | Check lint rules. |
| `npm run lint:fix` | Apply automatic lint fixes. |
| `npm test -- --run` | Run the test suite once. |
| `npm test` | Watch files and rerun tests. |
| `npm run coverage` | Run tests and collect coverage. |

Independent reference tests in `src/index/App/referenceCoordinates.test.ts` use points A–D from [Lantmäteriet's control-point sheet, dated 2006-05-03](https://www.lantmateriet.se/contentassets/0f296052c56d425bb180430084d491d9/kontrollpunkter.pdf). The fixtures use the direct-projection column, not the seven-parameter transformation column.

These tests check forward and inverse RT90, SWEREF 99 TM, and Bessel projections, plus RT90-to-SWEREF 99 TM conversion. Their numerical tolerance is 0.002 m against the published, rounded values. Other selectable projection zones have round-trip tests, and selected outputs have snapshots. Those tests detect regressions but do not establish independent accuracy for every zone.

## Reference systems and accuracy

The WGS84 option treats geographic coordinates as SWEREF 99 latitude and longitude for projection calculations. The app does not transform between WGS84 realisations, observation epochs, or heights. WGS84 and SWEREF 99 are distinct reference systems. For survey work that requires precise datum or epoch transformations, use a tool that supports those transformations. See [Lantmäteriet's WGS84 guidance](https://www.lantmateriet.se/sv/geodata/gps-geodesi-och-swepos/Referenssystem/Tredimensionella-system/WGS-84/).

Selectable RT90 variants use direct projection on GRS80. The RT90 2.5 gon V parameters match [Lantmäteriet's RT90–SWEREF 99 direct projection](https://www.lantmateriet.se/sv/geodata/gps-geodesi-och-swepos/Transformationer/RT-90---SWEREF-99/). Lantmäteriet reports a mean error just under 0.07 m and a maximum error just over 0.2 m for this transformation. The app does not apply a residual correction model.

The calculation modules also contain `besselRt90...` parameter sets. These project geographic coordinates on Bessel 1841 in the RT90 datum. They are not available in the app's projection selector and do not transform coordinates to WGS84 or SWEREF 99. Do not pass these parameter sets through `convertRow`, whose geographic intermediate assumes SWEREF 99.

Calculations retain full floating-point precision. The table and CSV export round grid coordinates to three decimal places. Millimetre output precision and the reference tests' numerical tolerance do not imply millimetre transformation accuracy.

## Credits and licence

Sweref Convert is a modernised port of [latlong.mellifica.se](https://latlong.mellifica.se). Its projection calculations derive from [Arnold Andreasson's coordinate converter](https://github.com/arnoldandreasson/latlong_mellifica_se).

The application uses SolidJS, SUID, Leaflet, Papa Parse, and i18next.

Released under the [MIT licence](LICENSE). Report bugs and feature requests in [GitHub issues](https://github.com/marcusasplund/sweref-convert/issues).
