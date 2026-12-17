# NBA Shot Prediction (ENGR 1050 final project, Fall 2026)

A PyTorch neural network, adapted from the ENGR 1050 Lecture 25 classifier, that predicts whether an NBA shot goes in from shot distance and closest-defender distance, and measures how much defender distance matters.

**Live site:** https://prakharmishra08.github.io/engr1050-final-project/

## Files
- `index.html`, `components.html`, `demo.html`, `style.css`: the project website (plain HTML/CSS on GitHub Pages)
- `media/`: figures produced by the notebook
- `code/nba_shot_prediction.ipynb`: the full notebook, with outputs
- `code/shot_logs_clean.zip`: the cleaned dataset (unzip `shot_logs_clean.csv` next to the notebook to re-run it)
- `code/cleaning_report.md`: every cleaning rule and dropped column, with reasons

Data: [NBA shot logs, 2014–15 season](https://www.kaggle.com/datasets/dansbecker/nba-shot-logs) (Kaggle), originally from the NBA's SportVU tracking. Built from the [ENGR 1050 project template](https://github.com/natrask/engr1050-project-template).
