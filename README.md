# Travel Planner

A Streamlit app that recommends travel destinations from a 500-row dataset, filtered by budget, trip length, trip type, transport and minimum rating, with an interactive Plotly chart of the matches.

## Features

- Sidebar filters: maximum budget, number of days, experience type (adventure or chill), transport options and minimum rating. All filters must match (AND logic).
- Sort the matching destinations by your chosen field.
- Interactive Plotly chart with zoom, hover details and image export.

## Data

`travel_500.csv` contains 500 destinations in India with columns `destination`, `cost` (about 5,000 to 25,000), `rating` (3.5 to 5.0), `type`, `location`, `days`, `best_time` and `transport`. It is a sample dataset for the project, not scraped or live travel data.

## Run it

```bash
git clone https://github.com/codinpanda/Travel-Planner.git
cd Travel-Planner
pip install -r requirements.txt
streamlit run streamlit_app.py
```

`travel_planner.ipynb` holds the exploration done before the app was built.

## Tools

Python, Streamlit, pandas, Plotly, Matplotlib.
