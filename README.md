# E-commerce Customer Behavior Analysis

A comprehensive data analysis project that explores customer behavior patterns in e-commerce, including demographic insights, purchasing trends, and statistical analysis.

## 📋 Project Overview

This project analyzes e-commerce customer behavior data to uncover meaningful insights about customer demographics, purchasing patterns, and behavioral trends. The analysis includes statistical computations, data visualization, and actionable insights.

## 📊 Dataset

**File:** `ecommerce_customer_behavior_dataset.csv`

The dataset contains customer information including:
- **Age** - Customer age
- **Purchase Amount** - Transaction amount in dollars
- **Behavior metrics** - Customer engagement and activity patterns
- **Demographic information** - Customer profile data

## 🛠️ Technologies Used

- **Python 3.x**
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computations
- **Matplotlib** - Data visualization
- **Seaborn** - Statistical data visualization
- **Plotly** - Interactive visualizations
- **Jupyter Notebook** - Interactive analysis environment

## 📁 Project Structure

```
E-commerce Customer Behavior Analysis/
├── README.md                                    # Project documentation
├── Final_Assignment_Python_Module.ipynb        # Main analysis notebook
├── ecommerce_customer_behavior_dataset.csv     # Customer dataset
├── Presentation_on_ecommerce_customer_behavior_analysis.pdf  # Presentation slides
├── Question_Set.pdf                             # Analysis questions
└── Metatext.docx                                # Additional documentation
```

## 🚀 Getting Started

### Prerequisites

```bash
pip install numpy pandas matplotlib seaborn plotly jupyter
```

### Installation

1. Clone the repository:
```bash
git clone https://github.com/fabiha-am/Ecommerce-Customer-Behavior-Analysis-Project.git
cd Ecommerce-Customer-Behavior-Analysis-Project
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook Final_Assignment_Python_Module.ipynb
```

## 📈 Analysis Sections

### Level 1: Basic Insights
- **Q1: Age Statistics** - Mean, Median, and Mode analysis
- **Q2: Purchase Amount Variance** - Variance, Standard Deviation, and Z-scores
- Visualization of age distribution and purchasing patterns

### Level 2: Advanced Analysis
- Comprehensive statistical analysis
- Correlation and relationship studies
- Behavioral pattern identification

### Level 3: Actionable Insights
- Business recommendations
- Customer segmentation insights
- Strategic recommendations for e-commerce optimization

## 📊 Key Features

✅ **Statistical Analysis** - Comprehensive statistical computations
✅ **Data Visualization** - Multiple visualization techniques
✅ **Exploratory Data Analysis** - In-depth data exploration
✅ **Reproducible Results** - Complete analysis in Jupyter Notebook
✅ **Well-Documented** - Clear explanations throughout

## 📝 Usage

Open the Jupyter Notebook and run cells sequentially to:
1. Load and explore the dataset
2. Perform statistical analysis
3. Generate visualizations
4. Derive insights

```python
# Example: Load data
import pandas as pd
dt = pd.read_csv('ecommerce_customer_behavior_dataset.csv')

# Example: Basic statistics
age_mean = dt['Age'].mean()
purchase_var = dt['Purchase Amount ($)'].var()
```

## 🎯 Key Insights

- Customer age distribution insights
- Purchase amount patterns and variations
- Customer behavior segmentation
- Statistical correlation analysis

## 📋 Files Description

| File | Description |
|------|-------------|
| `Final_Assignment_Python_Module.ipynb` | Main Jupyter Notebook with all analysis |
| `ecommerce_customer_behavior_dataset.csv` | Customer behavior dataset |
| `Presentation_on_ecommerce_customer_behavior_analysis.pdf` | Summary presentation slides |
| `Question_Set.pdf` | Original analysis questions |
| `Metatext.docx` | Additional documentation and notes |

## 🔍 Analysis Questions Covered

1. **Age Statistics** - Calculate Mean, Median, and Mode
2. **Purchase Variance** - Calculate Variance, Std Dev, Z-scores
3. **Customer Segmentation** - Identify customer groups
4. **Behavior Patterns** - Analyze purchasing behavior trends
5. **Correlation Analysis** - Study relationships between variables

## 📚 References & Resources

- Pandas Documentation: https://pandas.pydata.org/docs/
- Matplotlib Guide: https://matplotlib.org/
- Seaborn Tutorial: https://seaborn.pydata.org/
- NumPy Reference: https://numpy.org/doc/

## 📄 License

This project is part of a data analysis assignment.

## 👤 Author

**Fabiha AM**

## 🤝 Contributing

Contributions and suggestions are welcome! Please feel free to submit a Pull Request.

## ❓ Questions or Issues?

For questions about the analysis or to report issues, please open an issue in the repository.

---

**Last Updated:** June 2026
