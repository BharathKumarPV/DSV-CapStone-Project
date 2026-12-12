# SDG 6: Integrated Groundwater Quality Analysis

This project analyses Central Ground Water Board (CGWB) groundwater-quality observations for **Andaman and Nicobar Islands** using two related datasets: chemical parameters and physical-parameter records.

## Contents
- `SDG6_Groundwater_Quality_Integrated_Project.ipynb`: one-cell analysis workflow, designed to be run from top to bottom.
- `gwq_chemical_parameter_manual_cgwb_an_1961_2025.csv`: original chemical source dataset.
- `gwq_physical_parameter_manual_cgwb_an_1961_2025.csv`: original physical source dataset.
- Running the notebook creates `SDG6_Project_Output/` with the combined data, station summary, Folium HTML map, and Streamlit dashboard.

## Run
Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn folium streamlit streamlit-folium plotly
```
Place both CSV files beside the notebook, open the notebook, and run its single code cell.

Launch the dashboard after the notebook creates its files:
```bash
streamlit run SDG6_Project_Output/app.py
```

## Method
The datasets are matched using monitoring station, agency, and normalized calendar observation date. Chemical measurements and the actual recorded station coordinates are used for analysis and mapping. The notebook keeps the full chemical dataset as the left side of the merge, so chemical-only records remain in the result.

## Data limitations
The study area in these downloaded files is Andaman and Nicobar Islands, not all of India. Measurements that are blank in the source files remain missing. The map is a monitoring-station map, not a map of certified safe/unsafe water. Charts and summary statistics use only recorded numeric values.
