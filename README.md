
# Zomato Data Analysis

This repository contains a Jupyter notebook, `ZomatoAnalysis.ipynb`, that performs exploratory data analysis on a Zomato restaurant dataset loaded from SQLite.

## What this notebook does

- Loads the Zomato dataset from `zomato_rawdata.sqlite` using `sqlite3` and `pandas`
- Cleans rating values in the `rate` column
- Examines missing values and performs initial data quality checks
- Evaluates relationships between rating and online order availability
- Filters restaurants by cuisine type, including `North Indian` and `South Indian`
- Geocodes location names with `geopy` and builds a location lookup table
- Merges restaurant counts by location with coordinates
- Creates interactive heatmaps using `folium` and `folium.plugins.HeatMap`
- Provides a helper function `get_heatmap(cuisine)` to generate cuisine-specific heatmaps

## Files

- `ZomatoAnalysis.ipynb` - main notebook with analysis code and visualizations
- `zomato_rawdata.sqlite` - SQLite database used as the source data

## Requirements

Recommended packages:

- python 3.8+
- pandas
- numpy
- sqlite3 (standard library)
- geopy
- folium

## Install dependencies

Use pip to install the required packages:

```bash
pip install pandas numpy geopy folium
```

If you are using the notebook environment, you can also install packages from within the notebook.

## How to run

1. Open `ZomatoAnalysis.ipynb` in Jupyter Lab or Jupyter Notebook.
2. Ensure `zomato_rawdata.sqlite` is in the same folder or update the database path in the notebook.
3. Run the notebook cells sequentially from top to bottom.
4. After the geocoding step, run the heatmap section.
5. Use the `get_heatmap(cuisine)` function to view a heatmap for a specific cuisine, for example:

```python
get_heatmap('South Indian')
```

## Notes

- The notebook uses geocoding to look up coordinates for each location. This requires network access and can be slow.
- If the notebook kernel is restarted, rerun earlier cells to recreate data objects such as `locations`, `north_india_rest_count`, and `heatmap_df`.
- If `folium` is missing, install it with `pip install folium`.

## Suggested Improvements

- Add error handling for geocoding failures
- Cache geocoding results to avoid repeated lookups
- Save the final heatmap output to HTML for sharing
- Add more cuisine-specific analytics and visualizations
=======
# Zomato Data Analysis

This repository contains a Jupyter notebook, `ZomatoAnalysis.ipynb`, that performs exploratory data analysis on a Zomato restaurant dataset loaded from SQLite.

## What this notebook does

- Loads the Zomato dataset from `zomato_rawdata.sqlite` using `sqlite3` and `pandas`
- Cleans rating values in the `rate` column
- Examines missing values and performs initial data quality checks
- Evaluates relationships between rating and online order availability
- Filters restaurants by cuisine type, including `North Indian` and `South Indian`
- Geocodes location names with `geopy` and builds a location lookup table
- Merges restaurant counts by location with coordinates
- Creates interactive heatmaps using `folium` and `folium.plugins.HeatMap`
- Provides a helper function `get_heatmap(cuisine)` to generate cuisine-specific heatmaps

## Files

- `ZomatoAnalysis.ipynb` - main notebook with analysis code and visualizations
- `zomato_rawdata.sqlite` - SQLite database used as the source data

## Requirements

Recommended packages:

- python 3.8+
- pandas
- numpy
- sqlite3 (standard library)
- geopy
- folium

## Install dependencies

Use pip to install the required packages:

```bash
pip install pandas numpy geopy folium
```

If you are using the notebook environment, you can also install packages from within the notebook.

## How to run

1. Open `ZomatoAnalysis.ipynb` in Jupyter Lab or Jupyter Notebook.
2. Ensure `zomato_rawdata.sqlite` is in the same folder or update the database path in the notebook.
3. Run the notebook cells sequentially from top to bottom.
4. After the geocoding step, run the heatmap section.
5. Use the `get_heatmap(cuisine)` function to view a heatmap for a specific cuisine, for example:

```python
get_heatmap('South Indian')
```

## Notes

- The notebook uses geocoding to look up coordinates for each location. This requires network access and can be slow.
- If the notebook kernel is restarted, rerun earlier cells to recreate data objects such as `locations`, `north_india_rest_count`, and `heatmap_df`.
- If `folium` is missing, install it with `pip install folium`.

## Suggested Improvements

- Add error handling for geocoding failures
- Cache geocoding results to avoid repeated lookups
- Save the final heatmap output to HTML for sharing
- Add more cuisine-specific analytics and visualizations

