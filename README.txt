ONLINE LEARNING ENGAGEMENT ANALYTICS
CS307 - Data Analysis and Algorithms

Prepared by: Ahmad Hesham
Member 3 - Feature Engineering

DATASET SUMMARY
---------------
Student records: 16,909
Original columns: 44
New engineered features: 32
Final columns: 76

MAIN FILES
----------
engineered_students.csv:
    Complete engineered student dataset.

updated_data_dictionary.csv:
    Definitions and roles of all dataset columns.

updated_feature_roles.csv:
    Recommendations for subsequent analysis.

SUPPORTING FILES
----------------
Feature inventory, quality assessment,
transformation results, binary sparsity,
high correlation pairs, engagement grade
summary, validation report, engagement score
parameters, and group thresholds.

IMPORTANT NOTES
---------------
1. Do not use all 76 columns directly in PCA.

2. Exclude student IDs and academic outcomes
   from engagement-based PCA.

3. Compare original, winsorized, and logarithmic
   representations before selecting features.

4. The engagement score excludes academic grades.

5. Engagement categories are relative tertiles,
   not absolute engagement standards.

6. Preserve the 1,139 missing numeric grades.
   Exclude them only from analyses requiring grades.

7. Quiz availability must be distinguished from
   quiz participation.

8. All original records and columns were retained.

9. Some binary features are sparse and should be
   investigated before selection.

10. Final feature selection is Sarhan's responsibility.

11. PCA standardization is Andrew's responsibility.

12. Some original per-course rate variables may
    divide already averaged activity measures by
    course count. Review their interpretation
    before using them.

13. Engagement levels and composite scores should
    preferably be used for external interpretation
    when PCA includes their underlying activities.