Traffic Accident Data Analysis

This project analyzes traffic accident data to identify patterns related to road conditions, weather, and time of day, and visualizes accident hotspots.

Objectives:

Analyze accident trends by time of day
Identify top weather conditions and road conditions contributing to accidents
Visualize geographical hotspots using interactive maps

Dataset:

Source: Publicly available accident dataset (e.g., US Accidents (Kaggle)
 or local government datasets).
Format: CSV file (accidents.csv) containing at least:
Start_Time → Timestamp of accident
Weather_Condition → Weather during accident
Road_Condition → Road surface condition
Latitude, Longitude → Location for mapping

Installation:

Clone the repository and install dependencies:

git clone https://github.com/your-username/traffic-accident-analysis.git
cd traffic-accident-analysis
pip install pandas matplotlib seaborn folium

Usage

Place your dataset as accidents.csv in the project folder.

Run the script:

python analysis.py


Outputs:

Plots:

Accidents by hour of day
Accidents by weather condition
Accidents by road condition

Map: accident_hotspots.html → interactive heatmap of accident hotspots

Visualizations:

Accidents by Hour
Shows peak times of accidents (e.g., morning & evening rush hours).

Weather & Road Condition
Identifies environmental factors contributing to accidents.

Hotspot Map
Interactive heatmap (using Folium) to visualize accident-prone areas.

Conclusion

This analysis highlights when, where, and under what conditions accidents are most likely to occur, helping policymakers and road safety agencies focus their efforts effectively.