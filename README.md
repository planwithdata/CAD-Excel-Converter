# CAD ↔ Excel/CSV Converter (DMS)

A standalone **web application** for bidirectional conversion between Excel/CSV coordinate files and CAD DXF files. Supports both DMS (Degrees-Minutes-Seconds) geographic coordinates and numeric UTM/projected coordinates — with automatic format detection.

## Screenshots

<!-- Add screenshots to the /screenshots folder to display them here -->
![Web Interface - Upload](screenshots/upload_interface.png)
![Excel to CAD Conversion](screenshots/excel_to_cad.png)
![CAD to Excel Output](screenshots/cad_to_excel.png)

> _Place your `.png` screenshots in the `screenshots/` folder and update the filenames above._

---

## Features

### Excel/CSV → CAD (DXF)
- Parses `.xlsx`, `.xls`, and `.csv` files
- **Auto-detects coordinate format**: DMS (e.g., `79° 16' 28.1584" E`) or numeric UTM values
- Supports three geometry types: **Points**, **Polyline**, **Polygon** (auto-closed)
- Exports to DXF with separate named layers: `POINT_LAYER`, `LINE_LAYER`, `POLYGON_LAYER`

### CAD → Excel/CSV
- Reads DXF and DWG files
- Extracts POINT, LWPOLYLINE, and POLYLINE entities
- **Layer-based output**: Creates separate Excel sheets per layer and entity type
- **Computed metrics**: Polygon area (m²), line length (m), point sequence numbers
- Auto-converts coordinates to DMS format for geographic data, or keeps numeric for UTM

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python / Flask |
| Frontend | HTML / CSS / JavaScript |
| CAD I/O | ezdxf |
| Spreadsheet I/O | openpyxl, pandas |
| DMS Math | Custom WGS84 conversion utilities |

---

## Getting Started

### Prerequisites
- Python 3.8+
- _(Optional)_ ODA File Converter for DWG support

### Install & Run

```bash
pip install -r requirements.txt
python app.py
```

Open [http://localhost:5000](http://localhost:5000)

---

## Input Format

Excel/CSV files must have these exact column headers:

| Header | Description |
|--------|-------------|
| `Sr. No.` | Row number |
| `LONGITUDE` | Longitude in DMS or numeric |
| `LATITUDE` | Latitude in DMS or numeric |

### DMS Format Example

```
79° 16' 28.1584" E
11° 21' 14.1779" N
```

### Numeric (UTM) Format Example

```
733360.0
4512345.0
```

The app auto-detects the format — no manual selection needed.

---

## Output Structure (CAD → Excel)

For each layer in the CAD file, the output Excel has sheets:

| Sheet | Content |
|-------|---------|
| `{LAYER}_Points` | Sr. No., X/Lon, Y/Lat, Sequence No. |
| `{LAYER}_Line` | Vertices + Length (m) |
| `{LAYER}_Polygon` | Vertices + Area (m²) |

---

## Project Structure

```
CAD-Excel-Converter/
├── app.py              # Flask application
├── cad_exporter.py     # CAD export logic
├── cad_parser.py       # CAD import + layer handling
├── dms_utils.py        # DMS ↔ decimal conversion math
├── excel_parser.py     # Excel/CSV parsing
├── templates/          # HTML templates
├── static/             # CSS/JS assets
├── requirements.txt    # Python dependencies
├── screenshots/        # Project screenshots (portfolio)
└── README.md
```

---

## License

Standalone POC — InstaDigIN / UTCL.

---

> **Note:** This repository is a portfolio showcase. Source code is proprietary (InstaDigIN / UTCL internal project). For inquiries, reach out via [planwithdata.github.io](https://planwithdata.github.io).
