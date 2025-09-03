📄 README.md
# 🍽️ Geospatial & Text Analytics of Restaurant Data (Zomato-based Case Study)

This self-project explores **restaurant data from Zomato** using **geospatial techniques** and **text analytics**. The aim is to identify patterns in restaurant distribution, customer preferences, and pricing dynamics across different localities.  

---

## 🚀 Features
- 📍 **Geospatial Analysis** of restaurant density across Bangalore  
- 💬 **Text Analytics** on reviews & ratings to identify customer sentiment  
- 📊 **Data Visualization** with interactive heatmaps, bar charts, and scatter plots  
- 💵 Analysis of **cost distribution** and its correlation with restaurant types  
- 🍲 Insights into **popular cuisines and dining preferences**  

---

## 📂 Project Structure


zomato-data-analysis/
│── Dataset/ # Zomato dataset (CSV/JSON files)
│── notebooks/ # Jupyter notebooks for EDA & analysis
│── scripts/ # Python scripts for automation
│── Results/ # Generated plots & insights
│── requirements.txt # Dependencies
│── README.md # Documentation


---

## ⚙️ Installation & Setup

1. **Clone the repository**
```bash
git clone https://github.com/daminidsarma/zomato-data-analysis.git
cd zomato-data-analysis


Create and activate virtual environment

python -m venv venv
venv\Scripts\activate   # On Windows
source venv/bin/activate   # On Mac/Linux


Install dependencies

pip install -r requirements.txt


Run the notebooks
Open notebooks/ in Jupyter Notebook or JupyterLab.

🖼️ Example Insights

Heatmaps of restaurant concentration by location

Top cuisines and their average ratings

Wordclouds of most frequently mentioned dishes

Relationship between price for two and customer ratings

🛠️ Tech Stack

Python (pandas, numpy, matplotlib, seaborn, plotly, folium)

NLTK / TextBlob for text processing

Geospatial libraries (Geopandas, Folium, Leaflet.js)

Jupyter Notebook

🌟 Future Enhancements

Deploy interactive dashboard (Streamlit/Plotly Dash)

Extend dataset to multi-city restaurant analysis

Add topic modeling for deeper review analysis