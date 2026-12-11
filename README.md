# Spotify Tracks Analysis

A beginner data analysis project using Python and pandas on about 114,000 Spotify tracks.

**Dataset:** https://www.kaggle.com/datasets/yashdev01/spotify-tracks-dataset
(Download the CSV and keep it in the same folder as the notebook.)

## Questions I explored
1. Which genres are the most popular?
2. What do popular songs have in common?
3. Are explicit songs more popular?
4. Which genres are the most energetic?
5. How does Indian music compare to other genres?

## Key findings
- Pop-film and k-pop are the most popular genres (average popularity about 59 and 56).
- Audio features alone explain very little about popularity (all correlations below 0.1).
- Explicit songs are slightly more popular (about 37 vs 33).
- Death-metal, grindcore and metalcore are the most energetic genres.
- Indian music is much more acoustic than other genres (about 0.46 vs 0.28).

## What I did
Cleaned the data (removed index columns, missing values and duplicates), then used groupby, correlation and charts to answer each question.

## Tools
Python, pandas, matplotlib, Jupyter (VS Code)

## What I learned
- How to clean a real dataset: removing useless columns, missing values and duplicates.
- Why one song can appear many times (it is listed under different genres), so I used two tables: one for genre questions and one for song-level questions.
- How to use groupby and charts to answer questions from data.
- That a weak correlations is also a finding. Audio features like loudness and danceability explained very little about popularity.
- That correlation does not not mean cause.
- How to debug small errors, like a column name typo causing a KeyError.
- I was surprised that "happy" and "party" genres were as energetic as metal, and that Indian music was much more acoustic than other genres.
  
