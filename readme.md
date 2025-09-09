### HR Analytics Project
#### Overview

- In this project, I performed exploratory data analysis (EDA) and applied Principal Component Analysis (PCA) on an HR dataset. The dataset contains employee demographics, salary, performance, engagement, and other HR metrics. My goal was to understand the data, visualize patterns, and reduce dimensionality for better insights.

#### Steps Taken

1. Data Loading and Cleaning

- Loaded the dataset using Pandas and inspected the first rows, shape, and data types.

- Identified missing values and filled missing ManagerIDs using forward and backward filling by ManagerName.

#### Exploratory Data Analysis (EDA)

- Described numeric columns (mean, median, standard deviation).

- Plotted distributions of salaries, absenteeism, and engagement scores.

- Compared salaries by gender, marital status, and department.

- Visualized employee counts by department and performance scores.

- Analyzed recruitment sources, Diversity Job Fair participation, and manager team sizes.

#### Dimensionality Reduction with PCA

- Standardized numeric features before PCA.

- Applied PCA to reduce high-dimensional data to 2 components.

- Visualized employees in PCA space by department and performance score.

- Identified which variables contributed most to principal components.

- Applied PCA to engagement, satisfaction, and absences; found they explained a significant amount of variance.

#### Clustering Analysis

- Performed KMeans clustering on original numeric data and PCA-reduced data.

- Observed improved clustering silhouette scores after PCA, showing better group separation.

#### Visualizations

- Created histograms, boxplots, bar charts, scatterplots, heatmaps, and PCA biplots.

- Highlighted trends such as salary differences, engagement patterns, and absenteeism distribution.

#### Key Findings

- The average salary varies across departments, with Executive Office and IT/Software departments earning the most.

- Hispanic employees had the highest average salary.

- Engagement, satisfaction, and absences can be reduced to fewer dimensions while retaining important information.

- PCA improved clustering performance and helped visualize employee groupings by department and performance.

- Most employees did not attend a Diversity Job Fair (~90%).

- Managers Brannon Miller, Kelley Spirea, Kissy Sullivan, Michael Albert, and Elijiah Gray manage the largest teams.

#### Tools and Libraries

- Python , Pandas, NumPy

- Matplotlib, Seaborn for visualization

- Scikit-learn for PCA, StandardScaler, and KMeans

Conclusion

- This analysis helps summarize complex HR data into key insights. PCA is useful for reducing survey or performance metrics into main components, making reporting clearer. 
- Clustering and visualization reveal patterns and highlight trends that HR managers can use for better decision-making.