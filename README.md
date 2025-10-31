# Chicago Real Estate Analysis

## Overview
This repository contains a comprehensive data analysis project focused on the Chicago real estate market. The goal of this analysis is to explore key trends, identify factors influencing property prices, and provide data-driven insights for potential investors, policymakers, or real estate professionals.

## Features
* **Data Acquisition & Cleaning:** Scripts to import raw real estate data, handle missing values, and clean/transform features for analysis.
* **Exploratory Data Analysis (EDA):** Detailed visualizations and statistical summaries to understand the distribution of property prices, bedroom counts, location data, and time-based trends.
* **Feature Engineering:** Creation of new features (e.g., age of property, proximity to key landmarks/transit) to improve model performance.
* **Predictive Modeling:** Development of machine learning models (e.g., Linear Regression, Random Forest, Gradient Boosting) to predict property sale prices.
* **Interactive Visualizations:** Notebooks for interactive map-based visualizations of real estate activity across different Chicago neighborhoods.

## Project Structure

The repository is structured as follows:

/Chicago-Real-State-Analysis
│
├── HousesSoldData.csv        ← Raw dataset of Chicago residential sales  
├── chicago_real_state.ipynb   ← Jupyter notebook: full EDA, modelling, results  
├── chicago_real_state.html    ← HTML export of the notebook (for quick view)  
├── *.png                      ← Visualization outputs (e.g., heatmap, scatter plots)  
└── README.md                  ← Project documentation (this file)  
## Technologies Used

The project is built using Python and utilizes the following major libraries:

* **Python** (3.8+)
* **Pandas** and **NumPy** for data manipulation.
* **Matplotlib** and **Seaborn** for static visualizations.
* **Plotly** or **Folium** (for map-based interactive visualizations).
* **Scikit-learn** for machine learning models and pipelines.
* **Jupyter Notebook** for development and documentation.

## Getting Started

### Prerequisites

You need Python 3.8 or higher installed on your system.

### Installation

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/doublehm/Chicago-Real-State-Analysis.git](https://github.com/doublehm/Chicago-Real-State-Analysis.git)
    cd Chicago-Real-State-Analysis
    ```

2.  **Create and activate a virtual environment (recommended):**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On macOS/Linux
    venv\Scripts\activate     # On Windows
    ```

3.  **Install the required dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

## Usage

1.  **Run the Jupyter Notebooks:**
    ```bash
    jupyter notebook
    ```
2.  Navigate to the `notebooks/` directory and open the notebooks in sequential order (1.0, 2.0, 3.0) to follow the complete data analysis pipeline from data cleaning to model prediction.

## Data Source

The primary data for this analysis was sourced from [**Specify your actual data source here, e.g., the City of Chicago Data Portal, Kaggle, Zillow API, etc.**].

The dataset includes information such as:
* Property Address and Zip Code
* Sale Price
* Date of Sale
* Number of Bedrooms and Bathrooms
* Property Type (Condo, House, Multi-Family)
* Square Footage

## Key Insights

* **[Replace with your first key finding, e.g., "Proximity to the 'L' train system adds an average of 15% to property values."]**
* **[Replace with your second key finding, e.g., "The median price of single-family homes in the Loop district has increased by 8% year-over-year."]**
* **[Replace with your third key finding, e.g., "The predictive model achieved an R-squared score of 0.85, indicating a strong ability to predict property prices based on the features."]**

## Contributing

Contributions are welcome! If you have suggestions for new features, better models, or more insightful visualizations, please feel free to:

1.  Fork the repository.
2.  Create a new branch (`git checkout -b feature/AmazingFeature`).
3.  Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4.  Push to the branch (`git push origin feature/AmazingFeature`).
5.  Open a Pull Request.

## License

This project is licensed under the [**Choose a license, e.g., MIT License**] - see the `LICENSE` file for details.
