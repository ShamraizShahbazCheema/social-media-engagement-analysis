# Presentation and viva notes

## 2-minute talk
1. **Problem.** A clothing brand wants to know what to publish next on Instagram.
2. **Data.** 2,260 posts from a public teaching repository. One row is one post.
3. **Cleaning.** I removed 60 duplicates. 16 of them were hidden: the same post written as `TWITTER` and `Twitter`, or `1,524` and `1524.0`. I found them because post IDs were still repeating after a normal `drop_duplicates()`.
4. **Findings.** Positive captions have a median engagement of 55, neutral 38. Hashtag count makes no visible difference.
5. **Recommendation.** Run a 4-week test of positive against neutral captions on the brand's own posts.
6. **Scaling.** I ran the same job from 2,000 to 2 million rows. Pandas finished every size. Loading and cleaning took most of the time.
7. **Limitation.** The data is probably synthetic and not from Pakistan, so this is a method and an idea to test, not a market fact.

## Likely questions
- **Is this Big Data?** No, 2,260 rows is small. Big Data is about volume, velocity and variety that ordinary tools handle badly. The project shows how to measure when that starts.
- **Did Pandas fail?** No. It slowed down and used more memory. The limit depends on the machine, the operation and the deadline, not one fixed row count.
- **Why median, not mean?** A few popular posts pull the mean up (50.2 against a median of 46).
- **Why not fill missing likes or comments?** That would invent engagement. Those posts are left out of the engagement calculation.
- **Are the 2 million rows real?** No. They are the same 2,000 posts repeated 1,000 times, only to test speed and memory.
- **What is data leakage here?** Making a "high engagement" label from likes, then using likes to predict it. I used only followers, verified status, caption tone, hashtag count and hour.
- **How good is the classifier?** 77.5% on 160 test posts, against 53.1% for always guessing the bigger class. It is one split, so it is only a preview.
- **Do positive captions cause engagement?** Not proven. This is association, which is why the recommendation is a test.
- **What does the 95% interval mean?** I resampled the posts 5,000 times. The middle 95% of the results fall in that range.
