# Asset Delivery Team Dashboard

Interactive web dashboard recreated from the supplied **Asset Delivery Team Dashboard — June 2026** Excel workbook.

## Highlights
- KPI cards for received, delivered, opened and clicked
- Weekly delivered volume + open rate
- Delivery funnel
- Daily delivery trend
- Bounce/suppression loss breakdown
- Employee delivery ranking
- Agency delivery ranking
- Responsive layout for desktop/tablet/mobile

## Run locally
Because the dashboard uses an ES module, serve the folder with any static server:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.

## Source
The values were transcribed from the workbook's `_dash_calc` sheet so the web dashboard mirrors the existing June 2026 dashboard calculations.
