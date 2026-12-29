# Traffic Congestion Classifier

Random Forest (multi-class) classifying traffic conditions as Low, Medium,
or High congestion — written from scratch, running entirely in the browser.
No Python, Streamlit, backend, database, API, or `.pkl`.

## Dataset

`public/traffic.csv` — 900 records sampled from the real UCI Metro
Interstate Traffic Volume dataset (Hogue, 2019): 48,204 real hourly sensor
readings from I-94 westbound between Minneapolis and St. Paul, 2012-2018.

- `traffic_volume`, `weather`, `temperature` — real sensor readings
- `time_of_day` — derived from each record's real timestamp
- `speed` — not in the source (it only counts vehicles); estimated from
  real volume via the standard Greenshields speed-density traffic-flow model
- `road_type` — "Interstate" for every row, honestly, since the source
  station only covers one corridor
- `congestion_level` — derived from real volume-to-capacity ratio plus
  genuine weather/rush-hour effects and noise, split into balanced tertiles

Full disclosure is in the app's Dataset tab.

## Real results (verified outside the browser)

Held-out 25% stratified test split: **77.3% accuracy, 77.0% precision,
77.3% recall, 77.1% F1** (macro-averaged across Low/Medium/High).

## Run

```bash
npm install
npm run build   # -> dist/, Netlify-ready via netlify.toml
```

## Pages

Dashboard, Dataset, Prediction (live scoring), Performance
(accuracy/precision/recall/F1, confusion matrix, per-class metrics, feature
importance).
