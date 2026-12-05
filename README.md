# Final-Year-Project---CourtScout
This repository will doucment the full development for the CourtScout Application. The first semester primarily consisted of planning, documenting and creating a prototype for displaying a Minimum Viable Product (MVP) for the application.

## What is CourtScout?
CourtScout is a proposed web-based application that generates and compares two NBA shooting profiles:
**Recent Five-Game Profile:** Shooting statistics from the previous five games before the historical target game (k - 5 to k - 1)\
**Season-to-Date Profile:**: Shooting Statistics from all games played before the historical target game (1 to k - 1)

Both profiles are subject to evaluation against the target game's shot frequencies using the Mean Absolute Error (MAE) to determine which profile more closely represents the teams subsequent shooting behaviour

## Research Question
Which provides a more accurate representation of an NBA team's subsequent shooting behaviour: recent five-game statistics or season-to-date statistics?

## What Is A Target Game?
A Target Game is the historical game being selected for evaluation For example, if the target game was Game 56:

**Recent Five Games:** Reviews the shot statistics from games 51-55\
**Season-to-Date Profile**: Reviews the shot statistics from games 1-55\
**Actual Target Game**: Reviews shot statistics for Game 56

Target game is excluded from evaluation of the two profiles to prevent data leakage. MAE is used to determine which shot profile's distribution better represents the actual target games'

## Walk-Forward Evaluation
CourtScout will increment the target game chronologically, reconstruct the two shooting profiles and repeat the process until the NBA season concludes. The aggregated results determines which profile is more representive across multiple games.

## Current Technology Stack
**Python:** - Main Language\
**Pandas:** - Data Aggregation\
**Google Colab:**: Runtime Environment\

## Proposed Technology Stack
**DuckDB** - Backend Data Storage. Supports OLAP Queries\
**FastAPI** - API Development\
**Angular** - Frontend Development\
**TypeScript** - Main Language For Frontend\
**Plotly.js** - Interactive Shooting Visualizations\

## Current Development Status
### Semester 1:
Literature Review & Research\
Requirements Gathering & Risk Analysis\
User Stories\
Historical NBA Dataset Preprocessing\
Chronological Game Ordering\
Shooting Zone Classification\
Shooting Profile Generation (Recent, Season & Target Game)\
Mean Absolute Error (MAE) Calculations\

### Semester 2:
Automated Walk-Forward Evaluation\
Query Optimization\
DuckDB Integration\
FastAPI Development\
Angular Frontend Development\
Interactive Shooting Visualizations\
Software Testing & Performance Evaluation\
