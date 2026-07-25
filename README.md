# 🏨 Hotel Bookings Analysis

**Exploratory Data Analysis & Visualization**

This project performs an exploratory data analysis (EDA) on a hotel bookings dataset, uncovering insights about booking patterns, cancellations, and customer behavior through data cleaning, statistical analysis, and visualizations.

## 📌 Overview

The notebook walks through a complete EDA workflow — from raw, messy booking records to clean, analysis-ready data — and answers key business questions such as:
- When do bookings peak throughout the year?
- Which hotel type (city vs. resort) is more popular?
- What drives cancellations?
- Where do most guests come from?

## 🗂️ Workflow

1. **Importing Libraries & Loading Data** — NumPy, Pandas, Matplotlib, Seaborn, and Plotly Express for data handling and visualization.
2. **Data Overview** — inspecting shape, data types, and column info to guide the cleaning process.
3. **Data Cleaning**
   - Dropped the `company` column due to excessive missing values.
   - Removed duplicate rows.
   - Filled missing values: `country` → most frequent value (`PRT`), `agent` → median, `children` → mode.
   - Converted `reservation_status_date` to datetime for temporal analysis.
   - Detected outliers in the `children` column via boxplot.
   - Converted `is_canceled` and `is_repeated_guest` into readable `Yes`/`No` labels.
4. **Basic Statistics** — descriptive statistics (`df.describe()`) for numerical columns.
5. **Exploratory Data Analysis (EDA)**
   - Reservations by hotel type
   - Reservation cancellation rate (pie chart)
   - Family distribution (children, adults, babies)
   - Average Daily Rate (ADR) by hotel type
   - Top 5 countries by reservations
   - Reservations by month (seasonality)
   - Lead time vs. cancellation status
   - ADR by year and hotel type
   - Market segment distribution
6. **Geospatial Visualization** — interactive Plotly choropleth map showing the global distribution of bookings by country.
7. **Correlation Analysis** — heatmap of numerical feature correlations.

## 🔍 Key Insights

- **Seasonal Trends:** Bookings peak in July and August, indicating a strong summer season.
- **Hotel Type Preference:** City hotels receive more bookings than resort hotels.
- **Guest Behavior:** Most guests are not repeat customers, suggesting an opportunity for loyalty programs.
- **Cancellations:** Higher lead times correlate with increased cancellation rates, highlighting the need for more flexible booking policies.

## 🛠️ Tech Stack

- **Python**
- **Pandas**, **NumPy** — data manipulation
- **Matplotlib**, **Seaborn** — static visualizations
- **Plotly Express** — interactive charts and geospatial mapping

## 📁 Repository Structure

```
hotel-bookings-analysis/
├── hotel_booking_analysis_python.ipynb   # Main analysis notebook
├── hotel_booking_analysis_python.html    # Rendered HTML export of the notebook
├── hotel_bookings.csv                    # Dataset
└── newplot.png                           # Sample visualization output
```

## 🚀 Getting Started

### Prerequisites
- Python 3.9+
- Jupyter Notebook

### Installation
```bash
git clone https://github.com/Shimaasaid999/hotel-bookings-analysis.git
cd hotel-bookings-analysis
pip install pandas numpy matplotlib seaborn plotly jupyter
```

### Run the notebook
```bash
jupyter notebook hotel_booking_analysis_python.ipynb
```

Alternatively, open `hotel_booking_analysis_python.html` directly in a browser to view the pre-rendered analysis without running any code.

## 👤 Author

**Shimaa Said**
GitHub: [@Shimaasaid999](https://github.com/Shimaasaid999)
