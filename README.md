# Air Quality Data Analysis Using Python

## Project Overview

This project focuses on analyzing and visualizing an Air Quality Dataset using Python and its data analysis libraries. It allows users to load a CSV dataset, explore its contents, perform data cleaning, calculate descriptive statistics, and generate different types of visualizations.

The project is developed using Python in Jupyter Notebook.

### Objectives

* Load and explore an air quality dataset.
* Display dataset information, column names, and data types.
* Perform basic data analysis operations.
* Identify and handle missing values.
* Calculate descriptive statistics.
* Generate different visualizations to understand air quality trends and patterns.

## Technologies and Libraries Used

The following Python libraries are used:

* **NumPy:** Numerical operations.
* **Pandas:** Data manipulation and analysis.
* **Matplotlib:** Data visualization and chart creation.
* **Seaborn:** Statistical data visualization.
* **Datetime:** Date and time operations.
* **Pathlib:** File and directory management.

## Dataset Description

The project uses an Air Quality Dataset containing environmental measurements and pollutant concentrations.

Some important columns include:

| Column | Description |
| :--- | :--- |
| `Date` | Date of measurement |
| `Time` | Time of measurement |
| `CO(GT)` | Carbon Monoxide concentration |
| `C6H6(GT)` | Benzene concentration |
| `NOx(GT)` | Nitrogen Oxides concentration |
| `NO2(GT)` | Nitrogen Dioxide concentration |
| `T` | Temperature |
| `RH` | Relative Humidity |
| `AH` | Absolute Humidity |

## Project Features

### 1. Dataset Exploration

The program provides the following options:

* Display the first five rows.
* Display the last five rows.
* Display all column names.
* Display column data types.
* Display basic dataset information.

### 2. DataFrame Operations

The project performs different data analysis operations:

* Calculate average temperature.
* Display the top five hottest readings.
* Display the top five coldest readings.
* Find the date with the highest average CO concentration.
* Find the top five dates with the highest average NO2 concentration.

### 3. Missing Value Handling

The project provides four options for handling missing values:

* Display rows containing missing values.
* Replace missing values with `0`.
* Drop rows containing missing values.
* Replace missing values with a user-defined value.

### 4. Descriptive Statistics

The project calculates:

* Summary statistics.
* Mean of numeric columns.
* Median of numeric columns.
* Minimum and maximum values.
* Standard deviation.
* Variance.

### 5. Data Visualization

The project supports five types of charts:

* **Bar Chart:** Displays the top 10 average values grouped by a selected column.
* **Line Chart:** Shows changes in numeric measurements over time.
* **Scatter Plot:** Represents the relationship between two numeric columns.
* **Pie Chart:** Displays the distribution of values across low, medium, and high ranges.
* **Histogram:** Shows the frequency distribution of numeric data.

### 6. Chart Saving

* Generated charts can be saved in PNG format inside a folder named `charts`.
* The charts are saved with 300 DPI resolution for better image quality.

## Installation and Requirements

Make sure Python and Jupyter Notebook are installed.

Install the required libraries using:

```bash
pip install numpy pandas matplotlib seaborn
```

## How to Run the Project
Download or clone the project repository.

1. Open Jupyter Notebook.

2. Open the project .ipynb file.

3. Run the notebook cells in sequence.

4. Enter the CSV dataset file path when prompted.

5. Select the desired options from the menus.

6. Explore the dataset, perform analysis, and generate visualizations.

```
├── main.ipynb
├── air_quality.csv
├── charts/
│   ├── bar_chart.png
│   ├── line_chart.png
│   ├── scatter_chart.png
│   ├── pie_chart.png
│   └── histogram.png
└── README.md
```

# Applications
- Environmental data analysis.

- Air pollution monitoring.

- Understanding pollutant concentration patterns.

- Temperature and humidity analysis.

- Data cleaning and preprocessing.

- Statistical analysis and visualization.

 ## Conclusion
- This project demonstrates how Python can be used for data analysis and visualization of air quality measurements. It combines dataset exploration, data cleaning, statistical calculations, and graphical representations to make environmental data easier to understand and interpret.

- The project also provides practical experience with Pandas, NumPy, Matplotlib, and other Python libraries used in data analytics.

## Author
 *Bhargav*
 
