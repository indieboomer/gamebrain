# GAMEBRAIN - Neuro-Gameplay Similarity Analyzer

## Goal
Build an MVP that analyzes gameplay videos with TRIBE v2 and compares predicted fMRI-like brain-response patterns across games.

## Input
- A folder of gameplay videos: `a1...aN`
- Metadata per video: game title, genre, tags, optional segment labels

## Core pipeline
1. Load video
2. Split into fixed windows (e.g. 5–10s)
3. Run TRIBE v2 inference per window
4. Save:
   - global video embedding
   - per-window predicted fMRI response
   - aggregated ROI-level response
   - summary stats: mean, peak, variance, temporal change
5. Store all results in a structured local database

## Comparison features
For any game `aK`, compare against all others using:
- embedding cosine similarity
- ROI-to-ROI response similarity
- temporal similarity across windows
- difference maps: where and when signals diverge

## Output
- ranked list of most similar games
- ranked list of most different games
- final similarity score
- ROI heatmaps
- timeline charts
- JSON report + simple HTML dashboard

## Constraints
- Treat outputs as model predictions, not real neuroscience measurements
- Design for modularity, reproducibility, and batch processing
