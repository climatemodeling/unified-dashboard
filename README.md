LMT Unified DashBoard
=====================

The Land Model Testbed (LMT) unified dashboard illustrates the high-level results from analysis and benchmarking software in the form of data tables (similar to a 2-D heat map). It treats the result as a function of multiple independent (hyperdimensional) inputs and displays the result as a combination of the two inputs.

The dashboard is powered by [Tabulator](https://github.com/olifolkerd/tabulator), [Choices.js](https://github.com/Choices-js/Choices), [Slideout](https://github.com/Mango/slideout), and [dom-to-image](https://github.com/tsayen/dom-to-image). jsPDF is loaded from a CDN for PDF export.

The main functions of LMT Unified Dashboard include:

- **Be compatible with the CMEC JSON schema:** it can parse JSON files in the CMEC JSON schema and display results.
- **Hide/show columns:** users can hide columns in the table by right-clicking over the column header and choosing "Hide Column" or clicking the column title in the "Hide Columns" drop-down menu on the left side of the page.  After hiding, you can click the column titles in the "Hide Columns" drop-down menu to show the column again or click the cross sign in the menu to make all hidden columns appear immediately.
- **Move columns:** users can move columns in the table horizontally by dragging a column to the desired position. This implementation allows two columns to be compared side by side.
- **Transpose table:** users can transpose the table by reversely selecting the inputs in the X/column and Y/row menus on the left side of the page.
- **Sort rows along the column direction:** Click a column header to switch the three-status sorting of the table rows in the descending, ascending, and original orders based on the row values in the column. It is useful when we want to rank models, metrics, and others.
- **Collapse and expand rows:** the child rows can be collapsed to and expanded from their parent rows. So users can focus on the results at a higher level first and look at the details later.
- **Tooltip:** the cell value/attribute is shown in a  box next to it when users hover a table cell with a mouse.
- **Colorblind colors:** provide colorblind colors.
- **Highlight column groups:** Use the background color on the header to distinguish the columns.
- **Show custom logos:** the logo can be added to the top-left corner of the table.
- **Enable and disable tooltips:** users can toggle the switch in the left side panel to enable and disable tooltips (the cell value is shown when the cursor hovers over the cell)
- **Show/hide cell values:** users can toggle the switch in the left side panel to show and hide cell values.
- **Show/hide bottom titles:** users can toggle the switch in the left side panel to show and hide bottom titles.
- **Show/hide top titles:** users can toggle the switch in the left side panel to show and hide top titles.
- **Enable and disable screen height:** users can toggle the switch in the left side panel to enable and disable screen height (the table height will be limited to 82% of users' screen height when the option is enabled).
- **Scale and normalize cell values in the column and row direction:** users can select the scaling and normalization direction by clicking the checkboxes named row and column in the left side panel.  Users can further select the normalization methods in the drop-down menu below the checkboxes.
- **Show/hide the nested tree icons:** users can show and hide the nested tree icons by right-clicking the top-left cell and selecting the menu item of "Toggle Tree Icon".
- **Hide logo:** users can hide the logo in the top-left cell by right-clicking it and selecting the menu item "Hide Logo".
- **Clickable Cell:** users can click cells and then go to the HTML pages showing detailed results (this function is applicable to ILAMB results and will be extended to results of other benchmark software).


## Requirements

- Node.js 20.19+ or 22.12+ (required by Vite 8)
- npm

## Building the dashboard

Generated files are written to `dist/`. Do not edit files in `dist/` directly; change the sources under `assets/` or the scripts under `scripts/` instead.

```bash
npm install
npm run build:all
```

For a clean build that matches deployment:

```bash
./build.sh
```

`build.sh` runs `npm ci` followed by `npm run build:all`.

Available npm scripts:

| Script | Description |
| --- | --- |
| `npm run build` | Build the JavaScript bundle, CSS, and static files. |
| `npm run build:js` | Bundle `assets/js/lmt_tab.js` with Vite. |
| `npm run build:css` | Compile `assets/css/lmtstyle.css` with Tailwind CSS. |
| `npm run build:static` | Copy `index.html`, `savehtml.css`, images, and license files into `dist/`. |
| `npm run licenses` | Generate `dist/LICENSE.checker` from production dependencies. |
| `npm run build:all` | Run the full build and license report. |
| `npm run watch:js` | Rebuild the JavaScript bundle when source files change. |

To preview the built dashboard, serve `dist/` over HTTP:

```bash
python3 -m http.server 8000 --directory dist
```

Then open <http://localhost:8000/>. Serving over HTTP is required because the dashboard loads its configuration and result files with `fetch()`.

## Configuration

The dashboard looks for `_lmtUDConfig.json` next to `index.html`. All keys are optional. If the file is missing or does not define `udcJsonLoc`, the dashboard starts empty and you can load a CMEC JSON file with the file picker.

| Key | Type | Purpose |
| --- | --- | --- |
| `banner` | string | Title shown in the dashboard header. |
| `udcJsonLoc` | string | Path to the CMEC JSON results file, relative to `index.html`. |
| `udcDimSets` | object | Initial X/Y dimensions and fixed-dimension values: `{ "x_dim": "...", "y_dim": "...", "fxdim": { ... } }`. |
| `udcNormType` | string | Initial normalization: `standardized` (legacy spelling `standarized` is also accepted), `normalized[-1:1]`, or `normalized[0:1]`. |
| `udcNormAxis` | string | Initial normalization direction: `row` or `column`. |
| `ydimOrder` | object | Preferred order of top-level rows, keyed by Y dimension, e.g. `{ "metric": ["Ecosystem and Carbon Cycle", "Water Cycle"] }`. |
| `sortYdim` | object | Initial row sort, keyed by Y dimension, e.g. `{ "model": "asc" }`. |
| `columnGroupValues` | object | Column-group titles keyed by matching text, e.g. `{ "CMIP5": "CMIP5 Models" }`. |
| `setModelColorCycle` | boolean | Cycle model header colors by model source. |
| `includeColorBar` | boolean | Include the color bar when exporting an image. |
| `timesExpl` | number | Initial tree expansion level. |
| `logofile` | string | Logo file name under `image/`; use `"None"` to hide the logo. |

Example `_lmtUDConfig.json`:

```json
{
  "banner": "LMT Unified Dashboard",
  "udcJsonLoc": "results.json",
  "udcDimSets": {
    "x_dim": "model",
    "y_dim": "metric",
    "fxdim": {
      "region": "global",
      "statistic": "ANN"
    }
  },
  "udcNormType": "normalized[0:1]",
  "udcNormAxis": "column",
  "timesExpl": 1,
  "logofile": "rubisco_logo.png"
}
```

`udcDimSets.fxdim` must provide a value for every dimension that is not selected as X or Y. The dashboard displays missing result values as `-999`.

## Data format

The dashboard reads CMEC JSON documents containing:

- `DIMENSIONS.json_structure`: ordered list of dimension names.
- `DIMENSIONS.dimensions`: available values for each dimension. The `statistic` dimension may define an `indices` array instead of an object.
- `RESULTS`: nested result values indexed by the dimensions in `json_structure`.

## Project layout

| Path | Description |
| --- | --- |
| `assets/js/lmt_tab.js` | Main entry point and dashboard UI logic. |
| `assets/js/lmt_tool.js` | CMEC JSON to Tabulator row conversion. |
| `assets/js/tabOptions.js` | Tabulator configuration and cell click handling. |
| `assets/js/downloadFunctions.js` | Standalone HTML export callback. |
| `assets/js/globalVars.js` | State shared between modules. |
| `assets/html/index.html` | Dashboard page template. |
| `assets/css/lmtstyle.css` | Tailwind CSS entry point. |
| `assets/css/savehtml.css` | Styles used by exported HTML files. |
| `scripts/copy-static.mjs` | Copies static assets and expands license includes. |
| `scripts/licenses.mjs` | Generates the dependency license report. |
| `vite.config.mjs` | Vite bundle configuration. |
| `dist/` | Generated deployment output. |

## License

This project is distributed under the BSD-3-Clause license. See `LICENSE` and `dist/LICENSE.checker` for details.


## Example Sites
- https://climatemodeling.github.io/unified-dashboard/dist/
- https://lmt.ornl.gov/unified-dashboard
- https://www.ilamb.org/CMIP5v6/ILAMB_AR6/dashboard.html
- https://www.ilamb.org/CMIP5v6/IOMB_AR6/dashboard.html
