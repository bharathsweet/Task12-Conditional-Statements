# Task 12 – Conditional Statements Using Python

## Project Overview

This project demonstrates the use of Python conditional statements to classify data based on specific conditions.

The project uses the **Red Wine Quality Dataset** from the UCI Machine Learning Repository. Python conditional statements are applied to group quality scores into Low Quality, Medium Quality, and High Quality categories.

## Dataset Information

- **Dataset:** Red Wine Quality Dataset
- **Source:** UCI Machine Learning Repository
- **Records:** 1,599
- **Columns:** 12
- **Format:** CSV

Dataset Link: https://archive.ics.uci.edu/ml/machine-learning-databases/wine-quality/winequality-red.csv

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib

## Concepts Covered

- if statement
- elif statement
- else statement
- Conditional classification
- User-defined functions
- DataFrame operations
- Data visualization

## Project Implementation

### 1. Basic Conditional Statements

Used `if`, `elif`, and `else` to classify marks, age, and price based on different conditions.

### 2. Dataset Loading

Imported the Red Wine Quality Dataset using Pandas and displayed the first five records.

### 3. Quality Classification

Created a function named `classify_quality()` to classify quality scores:

- Quality score 4 or below – Low Quality
- Quality score 5 or 6 – Medium Quality
- Quality score above 6 – High Quality

### 4. Group Count Analysis

Calculated the total number of records in each quality category.

### 5. Manual Verification

Checked sample records to verify whether the assigned quality categories were correct.

### 6. Data Visualization

Created a bar chart using Matplotlib to display the distribution of wine quality groups.

## Results

The classification produced the following results:

| Quality Group | Number of Records |
|---|---:|
| Low Quality | 63 |
| Medium Quality | 1,319 |
| High Quality | 217 |
| **Total** | **1,599** |

## What I Learned

- Understood how conditional statements work in Python.
- Learned to apply conditions to real-world datasets.
- Practiced creating user-defined functions.
- Used Pandas for data classification and analysis.
- Created a bar chart to understand category distribution.

## How to Run

1. Download the notebook from this repository.
2. Open Google Colab.
3. Upload the `.ipynb` file.
4. Run all cells in sequence.
5. View the classification results and bar chart.

## Conclusion

This project helped me understand how Python conditional statements can be applied to real datasets. It also improved my knowledge of data classification, analysis, and visualization.

**Task 12 – Successfully Completed!**
