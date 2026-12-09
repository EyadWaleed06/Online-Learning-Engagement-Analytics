ONLINE LEARNING ENGAGEMENT ANALYTICS
CS307 - Data Analysis and Algorithms

Prepared by: Mohamed Sarhan
Member 4 - Feature Selection

DATASET SUMMARY
---------------
Records: 16909
Original Features: 76
Final Selected Features: 40

MAIN FILES
----------
04_Feature_Selection.ipynb
selected_features.csv

SUPPORTING FILES
----------------
removed_features.csv
selection_summary.csv

FEATURE SELECTION PROCESS
-------------------------
1. Removed userid identifier
2. Checked for constant features
3. Applied correlation analysis (threshold = 0.90)
4. Removed 23 correlated features
5. Applied variance threshold (threshold = 0.01)
6. Generated final dataset with 40 features