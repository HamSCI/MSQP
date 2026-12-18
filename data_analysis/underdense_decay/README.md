# Underdense echo decay times from MSQP recordings

Finds underdense meteor echoes in the WAV files WSJT-X saves during MSK144 operation,
fits each echo's decay time, and works out the path geometry from the station's
ALL.TXT. Three companion tools read the resulting `echoes.csv`. The aim is to compare
decay times across 10 m, 6 m and 2 m against the λ² scaling of underdense theory.

Maintainer: Rob Suggs, NN4NT.

## Install

Use [radioconda](https://github.com/radioconda/radioconda-installer), which provides
numpy, scipy and matplotlib. Then add the rest:

    mamba install -c conda-forge ephem cartopy

`cartopy` is only needed for `station_map.py`.

## Input data

One folder per receiving station and band, holding that station's WSJT-X WAV files
(`YYMMDD_HHMMSS.wav`) and its ALL.TXT. Name the folder
`RXCALL GRID SHOWER MonYY BAND`, for example `NN4SA EM64pp PER Aug26 6m`. MSQP recordings
are archived on Zenodo in the HamSCI community. Put the folders under a local `data/`
folder here; git ignores it.

Before analysing a folder, the script checks that it holds one band and one event:
- **WAV files:** each WAV's comment tag, which WSJT-X writes, must give the folder's band
  and MSK144, and its date must fall within a month of the month in the folder name.
  A file that fails (e.g. FT8 on another band before the shower) is left out, with a
  note. Only the tag's mode and frequency are used; its DX call and grid are sometimes
  wrong, so calls and grids come from ALL.TXT.
- **Whole folder:** it is skipped if its ALL.TXT decodes are on another band, if it has
  more than one ALL.TXT, or if most of its WAV files fail.

`--no-band-check` turns these checks off. Only MSK144 lines of ALL.TXT are read.

Stations in the receiver's own 4-character grid square (EM64 for NN4SA) are not
counted as underdense echoes: they arrive by ground wave, and at NN4SA their signals
rise and then sag for about 2 s, which fits as a long but false decay. They stay in
`echoes.csv` with the reason `local station`.

## Run

From this folder:

    python underdense_decay.py "data/NN4SA EM64pp PER Aug26 6m"
    python underdense_decay.py data/NN4SA*  --max-files 100

`--help` lists every option. Results go to `data/results/` (or `--out`):

- `echoes.csv`: one row per echo, with τ, plateau, SNR, the underdense test result,
  the transmit station and grid, path distance and azimuth, and the shower radiant's
  azimuth and elevation at the path midpoint.
- `<folder>/<YYMMDD_HHMMSS>.png`: audio and envelope for each WAV, with the fits.
- `tau_by_band.png` and `tau_power_by_band.png`: decay time by band, against λ².
- `tau_by_band_distance.png`: decay time by band, split by transmitter-receiver distance
  (under 500, 500–1000, 1000–1500, 1500–2300 and over 2300 km), each class with its own
  median. Underdense decay time scales as sec²φ, where φ is the half angle at the meteor
  between the two stations, so longer paths should give longer decays. Over 2300 km is
  too far for one meteor-scatter hop. Red dashed bars on the other bands mark the λ²
  scaling of the 6 m median for the same distance class.

Plot titles name the receiving station, shower and year, e.g. "NN4SA Geminids 2026".

τ is the **amplitude** e-folding time, A(t) = A₀ exp(−t/τ). The power e-folding time
used in underdense theory is τ/2, and is what `tau_power_by_band.png` plots.

## Tools for echoes.csv

| Script | Output |
|---|---|
| `plot_tau_by_band.py data/results/echoes.csv` | Redraws the three decay-time-by-band plots without reprocessing the WAVs |
| `station_map.py data/results/echoes.csv` | Maps of the receive site and every transmit station heard, per band, with and without callsigns |
| `coincident_echoes.py data/results/echoes.csv` | Echoes seen within 2 s on more than one band, grouped into events |

`plot_tau_by_band.py` and `station_map.py` import functions from `underdense_decay.py`,
so keep the scripts together in this folder.
