# Data: source, licence and dictionary

**Source:** [mrudukp/social-media-sentiment-analysis](https://github.com/mrudukp/social-media-sentiment-analysis), file `social_media_sentiment_raw.csv`, by Mrudula KP. Commit `9f81fe809d7cb37f7e1b3d666ed9cfffc47993d0`.

**Licence:** the source repository has no licence file. The CSV is therefore **not copied into this repository**. The notebook downloads it from the original link into `data/raw/`, and that file is never edited.

**Provenance:** the author does not say how the data was collected. There are only 150 different captions in 2,260 rows, and they follow templates, so the data is very likely synthetic. It is not data from Pakistani clothing brands.

**Unit:** one row = one post. 2,260 rows, 13 columns, January 2023 to December 2024.

| Column | Type | Meaning | Missing |
|---|---|---|---|
| post_id | Identifier | Post ID | 0 |
| timestamp | Date/time | When it was posted (time zone not stated) | 0 |
| platform | Categorical | Twitter, Instagram, Facebook, TikTok, LinkedIn | 0 |
| user | Identifier | Account name | 0 |
| followers_count | Numerical (stored as text) | Followers of the account | 90 |
| verified | Categorical | Yes / No | 44 |
| text | Text | Caption | 0 |
| hashtags | Text | Hashtags, separated by spaces | 788 |
| country | Categorical | 12 countries | 126 |
| likes | Numerical | Likes (8 rows hold -1, which is invalid) | 0 |
| retweets_shares | Numerical | Shares or retweets | 0 |
| comments | Numerical | Number of comments | 46 |
| sentiment | Categorical | Positive / Neutral / Negative (labelling method not stated) | 33 |

Columns created in the notebook: `hashtag_count`, `engagement` (likes + comments + shares), `follower_group`.
