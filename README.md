# What Instagram content gets attention?

**Project 1, Big Data Analytics** by Muhammad Ali (F2023376095) and Shamraiz Shahbaz Cheema (F2023376245)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ShamraizShahbazCheema/social-media-engagement-analysis/blob/main/notebooks/Project1_Social_Media_Engagement.ipynb)

A clothing brand posts on Instagram and wants to know what to publish next. This project answers with a CSV, Google Colab and Pandas, then measures what changes as the data grows from 2,000 to 2 million rows.

> The dataset is a public teaching file, probably synthetic, and **not** from Pakistani clothing brands. The results show the method. They are not facts about Pakistan.

## Result

**Recommendation:** run a 4-week test of positive captions against neutral captions on the brand's own Instagram, keeping hashtags few and constant.

![Positive captions get the most engagement](charts/03_sentiment.png)

- **Positive captions do best:** median engagement 55, against 46 for negative and 38 for neutral. This holds in small, medium and large accounts.
- **Hashtag count makes no visible difference:** medians stay between 46 and 48 for 0 to 3 hashtags.

## Data quality

| Check | Result |
|---|---|
| Rows, columns | 2,260 and 13 |
| Exact duplicates | 44 |
| Duplicates hidden by formatting | 16 |
| Rows after cleaning | 2,200 (595 Instagram) |
| Invalid likes (-1) | 8, set to missing |

Source, licence and data dictionary: [data/README.md](data/README.md)

## Scaling experiment

The larger files are repeated copies of the same 2,000 posts. They test the computer only.

| Rows | File | Memory | Load | Clean | Analyse | Total |
|---:|---:|---:|---:|---:|---:|---:|
| 2,000 | 0.3 MB | 1 MB | 0.008 s | 0.008 s | 0.002 s | 0.018 s |
| 20,000 | 3.1 MB | 13 MB | 0.039 s | 0.037 s | 0.005 s | 0.081 s |
| 200,000 | 30.7 MB | 128 MB | 0.3 s | 0.3 s | 0.034 s | 0.7 s |
| 2,000,000 | 306.6 MB | 1,278 MB | 2.8 s | 3.0 s | 0.3 s | 6.1 s |

Measured with pandas 3.0.5 on a 2-core Linux machine; your times will differ. Pandas did not fail. Loading and cleaning took 95% of the time at 2 million rows. Spark becomes useful when the data no longer fits in one machine's memory or the job must finish faster than one machine allows.

## Run it

**Colab:** press the badge above, then Runtime > Run all. The dataset downloads by itself.

**Your computer:**
```bash
git clone https://github.com/ShamraizShahbazCheema/social-media-engagement-analysis.git
cd social-media-engagement-analysis
pip install -r requirements.txt
jupyter notebook notebooks/Project1_Social_Media_Engagement.ipynb
```

## Files

| Path | Content |
|---|---|
| `notebooks/` | Full analysis with outputs |
| `report/` | Two-page project description and full 4-page report |
| `charts/`, `results/` | Charts and tables made by the notebook |
| `data/README.md` | Source, licence note, data dictionary |
| `docs/viva_notes.md` | Presentation and viva notes |

## Credit

Dataset: [mrudukp/social-media-sentiment-analysis](https://github.com/mrudukp/social-media-sentiment-analysis) by Mrudula KP. The analysis here was written separately.
