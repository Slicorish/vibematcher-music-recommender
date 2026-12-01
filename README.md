# 🎵 VibeMatcher: Explainable Music Recommender

**A content-based music recommender that scores every song against your taste profile and tells you exactly why each one was picked.**

Built for CodePath's AI110 (Applied AI) course. Instead of a black-box model, VibeMatcher uses a transparent weighted score across 11 song traits, so every recommendation can be explained and audited for bias. It later became the core of my final project, [Concert Finder](https://github.com/Slicorish/concert-finder).

```
#1  Focus Flow
    LoRoom · lofi · focused
    Score: 0.99 / 1.00  ████████████████████
    Why:
      • genre match (lofi) +0.20
      • mood match (focused) +0.20
      • energy close to target +0.15
      ...
#2  Midnight Coding
    LoRoom · lofi · chill
    Score: 0.88 / 1.00  ██████████████████░░
    Why:
      • genre match (lofi) +0.20
      • mood related (chill ~ focused) +0.10
      ...
```

## What it does

- **Scores songs on 11 traits** (genre, mood, energy, valence, acousticness, danceability, tempo, speechiness, instrumentalness, popularity, length) with closeness scoring, `1 − |song − target|`, and hand-tuned weights that sum to 1.
- **Partial credit** for related genres and moods (e.g. chill ~ focused).
- **Explains every pick** with the per-trait contribution to its score.
- **Stress-tested:** weight-sensitivity experiments and 12 adversarial profiles (typos, unknown genres, empty profiles) that exposed silent failures. Those findings shaped the input guardrails in Concert Finder.
- **Bias analysis** of the catalog and the scoring design, written up in the [model card](model_card.md).

## Tech stack

Python · pandas · pytest · CSV dataset I extended from 10 to 23 songs and from 5 to 9 numeric traits

## How I used Claude Code

I used Claude Code as a pair programmer while building and testing the recommender. The design decisions were mine: which traits to add, how to weight them, and how to measure bias. I checked the results by running the experiments and adversarial profiles myself, and wrote up what I found in the [model card](model_card.md).

## Run it

```bash
pip install -r requirements.txt
python -m src.main      # top-5 recommendations for the sample profiles
pytest                  # run the tests
```

The full assignment write-up, including the scoring recipe, experiments and bias notes, is in [ASSIGNMENT.md](ASSIGNMENT.md).
