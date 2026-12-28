# Piero Hincapié | Defensive Duel Analysis (2023/24)

**The Football Vizionary**

A spatial and statistical assessment of Piero Hincapié's ground defensive duels and aerial ability during Bayer Leverkusen's unbeaten 2023/24 Bundesliga campaign. The study uses StatsBomb Open Data from all 34 Leverkusen league fixtures to examine the frequency, outcomes and spatial distribution of Hincapié's engagements.

## Visualisation

![Piero Hincapié's ground and aerial duel maps, Bundesliga 2023/24](piero_hincapie_defensive_duel_profile_2023_24.png)

## Methodology

### Ground defensive duels

The ground duel map uses a bespoke contest-based framework rather than an official StatsBomb possession-regain metric.

- **Successful tackles:** Won, Success In Play, Success Out, Lost In Play and Lost Out. These outcomes reflect a challenge that dispossesses an opponent, even where the opposition subsequently retains or recovers possession.
- **Successful 50/50s:** Won, Success To Team and Success To Opposition.
- **Unsuccessful engagements:** Lost 50/50s, Dribbled Past events and retained defensive fouls.
- Offensive and identifiable unrelated fouls, plus fouls explicitly linked to aerial events, are excluded. Remaining fouls are a proxy for unsuccessful ground challenges, not a guarantee that every event was a ground duel.
- Potentially duplicated engagements are identified through event linkage and temporal proximity. Manual video review confirmed that a foul and a Lost In Play tackle in match 3895210 represented the same engagement; the foul was retained and the tackle excluded (event ID `ec649403-2004-4e72-a81c-8de1ae5092dd`).

### Aerial duels

The aerial map includes both attacking and defensive contests, using the StatsBomb event framework:

- **Successful:** Pass, Clearance, Miscontrol or Shot events explicitly flagged as `aerial_won`.
- **Unsuccessful:** Duel events classified as Aerial Lost.

Headed actions without an aerial-win flag are not automatically treated as aerial wins. Opposition event links are used for validation, and only Hincapié's own records are counted. Nearby or linked potential duplicates require contextual review rather than automatic removal.

### Spatial analysis and metrics

- Events are plotted on the native StatsBomb 120 × 80 pitch using `mplsoccer`.
- The pitch is divided into three longitudinal thirds and three lateral channels.
- Success rates are calculated as successful contests divided by all retained classified contests.
- Per-90 metrics use regulation-time minutes derived from lineup position intervals, excluding additional stoppage time.
- Invalid or missing coordinates are excluded from the maps, not the season-wide duel denominators. Scatter-point counts are checked against spatially valid event counts.

## Run the analysis

Install the dependencies in a Python environment:

```bash
pip install -r requirements.txt
```

Open `piero_hincapie_defensive_duel_analysis_2023_24.ipynb` in Jupyter Notebook and run the cells in sequence. The notebook retrieves StatsBomb Open Data using `statsbombpy`; an internet connection is required.

## Repository files

| File | Purpose |
| --- | --- |
| `piero_hincapie_defensive_duel_analysis_2023_24.ipynb` | Data extraction, filtration, validation, analysis and plotting |
| `piero_hincapie_defensive_duel_profile_2023_24.png` | Final high-resolution dual pitch map |
| `requirements.txt` | Python dependencies |
| `README.md` | Project overview and methodology |

## Data source and credit

Data: [StatsBomb Open Data](https://github.com/statsbomb/open-data). The dataset and associated materials remain subject to the provider's terms. See the [StatsBomb Open Data terms](https://github.com/statsbomb/open-data#terms--conditions) and [media pack](https://statsbomb.com/media-pack/) for publication attribution requirements.

**Analysis & Visualisation: The Football Vizionary**

[X / The Football Vizionary](https://x.com/VizionaryFC)
