# 🎵 Music Pattern Analysis

An exploration of audio-feature patterns across 114,000 Spotify tracks spanning 114 genres danceability, energy, valence, acousticness, tempo, key, and more. Includes an interactive browser dashboard and a full, runnable Jupyter-notebook analysis.

## Contents

| File | Description |
|---|---|
| `music_pattern_dashboard.html` | Self-contained interactive dashboard. Genre "equalizer," mood quadrant, correlation matrix, popularity trends, key/mode/time-signature breakdowns, and a sortable table of all 114 genres. |
| `music_pattern_analysis.ipynb` | Jupyter notebook with the full exploratory analysis: code, charts, and written findings. Runs top to bottom with no extra setup. |
| `dataset.csv` | Source data — one row per track, 20 columns of metadata and audio features. |

## Dataset

- **113,999 tracks** across **114 genres**, ~1,000 tracks per genre
- **29,859 unique artists**
- Audio features per track: `danceability`, `energy`, `loudness`, `speechiness`, `acousticness`, `instrumentalness`, `liveness`, `valence`, `tempo`, `key`, `mode`, `time_signature`, plus `popularity` and `duration_ms`

## Running the dashboard

The dashboard is a single HTML file — no build step, no server.

1. Download `music_pattern_dashboard.html`
2. Open it in any modern browser (double-click, or drag it into a browser window)

It needs an internet connection on first load to pull in Chart.js and fonts from a CDN; the track data itself is embedded in the file.

## Running the notebook

```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook music_pattern_analysis.ipynb
```

Then **Kernel → Restart & Run All**. Every chart is generated live from `dataset.csv` — just make sure the CSV is in the same folder as the notebook (or update the `pd.read_csv(...)` path in the first code cell).

## Key findings

- **Genre is the strongest predictor of audio character** — danceability, acousticness, and energy vary far more between genres than within them.
- **Energy and loudness are nearly redundant** as features; acousticness is their strongest inverse.
- **No single audio feature reliably predicts popularity.** Popular tracks lean slightly more danceable and less acoustic, but the effect is small.
- **Major-key, 4/4, mid-tempo (90–130 BPM) tracks dominate** the catalog.
- **Mood (valence × energy) splits the catalog into four usable clusters** — a natural basis for playlist or recommendation features.

