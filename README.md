# Dots Glasses Customer Analysis

## Overview
Data analysis and visualization of Dots Glasses potential customer survey data. This project explores customer demographics, behaviors, and factors influencing eyewear usage to identify patterns and insights for targeted marketing strategies.

## Dataset Information
- **Total Records:** 3,220 customers
- **Features:** 29 variables
- **Source:** Dots Glasses Potential Customer Survey Data

### Key Variables
#### Demographics
- Age, Country, Gender, Annual Family Income
- Education Status, Marital Status

#### Lifestyle Factors
- Screen time (TV, work, total)
- Physical activity (indoor/outdoor sports)
- Sleep hours

#### Health & Family History
- IQ scores
- Diabetes status
- Parental eyewear history

#### Behavioral Traits
- Subscription services (OTT, Gym)
- Social connections (number of friends)
- Habits (spicy food preference, desserts)
- Life circumstances (career change intention, debt, kids)
- Lifestyle choices (alcohol, smoking)

#### Target Variable
- **Wear Specs:** Whether the customer wears glasses (binary)

## Analysis Components

### 1. Data Loading & Exploration
- Dataset import from Excel file
- Initial data inspection
- Shape and structure analysis

### 2. Data Quality Assessment
- Missing value analysis
- Data type verification
- Unique value identification

### 3. Descriptive Statistics
- Summary statistics for numerical features
- Distribution analysis
- Categorical variable frequencies

### 4. Data Visualization
- Correlation heatmaps
- Distribution plots
- Feature relationships

## Requirements

```python
pandas>=1.3.0
numpy>=1.21.0
matplotlib>=3.4.0
seaborn>=0.11.0
openpyxl>=3.0.0
jupyter>=1.0.0
```

## Installation

1. Clone the repository:
```bash
git clone https://github.com/rohith132809/dots-glasses-customer-analysis.git
cd dots-glasses-customer-analysis
```

2. Install required packages:
```bash
pip install -r requirements.txt
```

## Usage

1. Ensure the dataset file is in the same directory as the notebook
2. Open Jupyter Notebook:
```bash
jupyter notebook customer_survey_analysis.ipynb
```
3. Run all cells to execute the analysis

## Project Structure

```
dots-glasses-customer-analysis/
│
├── customer_survey_analysis.ipynb    # Main analysis notebook
├── README.md                          # Project documentation
├── .gitignore                         # Git ignore file
└── requirements.txt                   # Python dependencies (to be added)
```

## Key Findings
*Analysis in progress. Key insights will be added here upon completion.*

## Future Work
- Feature engineering for predictive modeling
- Machine learning model development
- Customer segmentation analysis
- Recommendation system for targeted marketing

## Author
rohith132809

## License
This project is open source and available for educational and research purposes.

---
*Last updated: December 2025*
