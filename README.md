# Historical Analysis of NBA Shooting

A data analysis and visualization project exploring the historical evolution 
of NBA shooting strategy from 2007 to 2022.

**Contributors:** Calvin Crosby, Samuel Hughes, Tarun Kumar Reddy Etikala, 
and Prathiksha Mohan Raje Urs

---

## Project Goals

- Visualize the historical evolution of NBA shooting strategy
- Analyze the analytics behind NBA shot selection
- Build a machine learning model to predict shooting performance

---

## Data Sources

- **NBA Shot Locations** — Shot data since 2007 including shot technique, 
  court coordinates, and outcome. Pulled from [nba.com/stats](https://www.nba.com/stats) 
  using the Python `nba_api` package
- **Points Per Game** — Season-level scoring averages scraped from 
  [basketball-reference.com](https://www.basketball-reference.com) using R's `rvest` package

---

## Key Findings

- NBA teams score about 10 more points per game today compared to 2007
- Shooting accuracy has remained largely flat across all shot zones
- The rise in scoring is driven by a strategic shift — fewer mid-range 
  two-point shots, more three-pointers
- A mid-range two-pointer has a similar make percentage to a three-pointer, 
  but is worth one less point — making it a poor value shot
- By 2022, shot selection was heavily concentrated at the three-point line 
  and close to the basket, compared to the more evenly distributed 
  shot chart in 2007

---

## Machine Learning Model

- **Model:** L1 Logistic Regression
- **Goal:** Predict the probability of a given shot being made
- **Performance:** 62% accuracy, 0.6461 AUC on out-of-sample data
- **Top predictive features:** Dunks, layups, and driving shots
- **Least predictive:** Shot distance and horizontal location

---

## Tools & Technologies

- Python (`nba_api`)
- R (`rvest`, `ggplot2`)
- Logistic Regression (L1 regularization)

---

## Presentation

For full project slides, visit: [Presentation.pdf](./Presentation.pdf)
