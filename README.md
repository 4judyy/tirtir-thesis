# TIRTIR Social Reactions Pipeline

A reproducible Python notebook for studying how social media recommendation algorithms shape consumer engagement and emotional contagion, using TIRTIR's Mask Fit Red Cushion shade expansion as a case study.

## What It Does

This pipeline collects (or imports) social media data from TikTok and RedNote/Xiaohongshu, normalizes it into a shared schema, classifies emotions and cognitive responses, and produces analysis-ready CSVs and thesis-quality charts.

**Pipeline stages:**

1. Data collection/import (TikTok scraping, RedNote CSV/JSON import, manual CSV fallback)
2. Schema normalization (unified comment-level dataset)
3. Data cleaning (dedup, language detection, handle hashing)
4. Emotion classification (OpenAI LLM or local HuggingFace model)
5. Manual validation (sample export + agreement metrics)
6. Analysis (summary tables by platform, period, emotion)
7. Visualization (matplotlib charts saved as PNGs)

## Quick Start

### 1. Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate   # macOS/Linux
# .venv\Scripts\activate    # Windows
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

```bash
cp .env.example .env
```

Edit `.env` to add your OpenAI API key (optional — the notebook works without it using a local HuggingFace model or rule-based fallback).

### 4. Run the notebook

```bash
jupyter notebook tirtir_social_reactions.ipynb
# or open in VS Code / Cursor
```

The notebook ships with **demo mode enabled** (`USE_DEMO_DATA = True`). It will run end-to-end with synthetic data, no API keys or real data needed.

## Using Real Data

Set `USE_DEMO_DATA = False` in the Config cell, then choose one or more data sources:

### Option A: TikTok Scraping (experimental)
Install `TikTokApi` and let the notebook attempt scraping. This is **optional and may break** — the notebook gracefully falls through to the manual CSV path if scraping fails.

### Option B: RedNote/XHS Import
Place CSV or JSON exports (e.g. from MediaCrawler) in `data/raw/rednote/`. The notebook auto-imports all files in that directory.

### Option C: Manual CSV Fallback
1. Fill out `manual_data_template.csv` with your collected data.
2. Save it as `data/raw/manual_data.csv`.
3. The notebook validates and normalizes it into the shared schema.

## Outputs

| Path | Description |
|------|-------------|
| `data/processed/cleaned_comments.csv` | Cleaned, deduplicated, language-tagged dataset |
| `data/processed/classified_comments.csv` | Emotion + cognitive response classifications |
| `data/validation/manual_validation_sample.csv` | Sample for manual validation |
| `data/validation/validation_results.csv` | Agreement metrics (after manual labels are filled) |
| `data/analysis/emotion_by_platform.csv` | Emotion distribution by platform |
| `data/analysis/emotion_by_period.csv` | Emotion distribution by time period |
| `data/analysis/intensity_by_platform_period.csv` | Average intensity by platform and period |
| `data/analysis/engagement_by_emotion.csv` | Engagement metrics by emotion |
| `data/analysis/theme_by_platform.csv` | Cognitive response themes by platform |
| `data/analysis/valence_by_platform.csv` | Valence distribution by platform |
| `figures/emotion_by_platform.png` | Emotion distribution chart |
| `figures/emotion_by_period.png` | Emotion by time period chart |
| `figures/intensity_by_platform_period.png` | Intensity trends chart |
| `figures/engagement_by_emotion.png` | Engagement metrics chart |
| `figures/theme_by_platform.png` | Cognitive response themes chart |

## Time Periods

| Period | Date Range |
|--------|------------|
| T1_before | Jan 1 – Mar 31, 2024 |
| T2_during | May 1 – Aug 31, 2024 |
| T3_after | Sep 1 – Dec 31, 2024 |

## Ethics

- **Public data only.** Only collect and analyze publicly available posts and comments.
- **Anonymize users.** Creator handles are SHA-256 hashed before storage. Never store or publish personally identifying information.
- **Use excerpts carefully.** When quoting comments in your thesis, paraphrase or use short excerpts. Do not reproduce full usernames, profile photos, or private content.
- **Respect platform terms.** Scraping functions are provided for research convenience. Review each platform's Terms of Service before collecting data at scale.
- **Data minimization.** Only collect data relevant to your research questions. Delete raw data when no longer needed.

## Project Structure

```
.
├── tirtir_social_reactions.ipynb   # Main notebook
├── requirements.txt                # Python dependencies
├── .env.example                    # Environment variable template
├── manual_data_template.csv        # Manual CSV template
├── README.md
├── data/
│   ├── raw/                        # Raw collected data
│   │   ├── tiktok/                 # TikTok JSON exports
│   │   ├── rednote/                # RedNote CSV/JSON exports
│   │   └── manual_data.csv         # Manually filled CSV
│   ├── processed/                  # Cleaned + classified data
│   ├── analysis/                   # Summary tables
│   └── validation/                 # Validation samples + results
└── figures/                        # PNG charts
```
