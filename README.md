# Urban Heat Risk Mapper

Built for Hack-O-Ween (October 2026), where our team was selected.

A Streamlit app that maps urban heat risk across a city grid. It combines building, park and cell-level GeoJSON layers, scores each cell for heat risk, and recommends cooling interventions for the hottest areas.

## Tech stack
- Python, Streamlit, streamlit-folium
- GeoPandas, Folium, Branca, Pandas

## Run it
```bash
cd heat-mapper
pip install streamlit streamlit-folium geopandas folium branca pandas
streamlit run realapp.py
```

## How it works
- `fetch_data.py` pulls the geographic layers (buildings, parks, grid cells).
- `logic.py` scores heat risk per cell and generates recommendations.
- `realapp.py` renders the interactive map and dashboard.
