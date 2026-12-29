# Skill Demand Analysis

## 1. What are the most demanded skills for top 3 data roles and how do they vary in US and India? 

To find the most demanded skills for the top 3 most popular data roles. I filtered out those positions by which ones were the most popular, and got the top 5 skills for these top 3 roles. This query highlights the most popular job titles and their top skills, showing which skills I should pay attention to depending on the role I'm targeting.

View for more details: [Skill_demand.ipynb](Skill_Demand.ipynb)

### Visualize Data

```
fig, ax = plt.subplots(len(job_titles), 1)

for i, job_title in enumerate(job_titles):
    df_plot = df_skills_perc[df_skills_perc['job_title_short'] == job_title].head(5)[::-1]
    sns.barplot(data=df_plot, x='skill_percent', y='job_skills', ax=ax[i], hue='skill_count', palette='dark:b_r')

plt.show()
```

### Results (US):

![Visualization for Top skills in US](images/Likelihood_of_skills(US).png)


### Results (India):

![Visualization for Top skills in India](images/Likelihood_of_skills(IN).png)

### Insights

* **SQL and Python form the universal core:** Both skills rank in the top 5 across every role in both markets. SQL leads Data Analyst (~51%) and Data Engineer (~68%) postings, while Python dominates Data Science (69.6% in India vs. 72.0% in the US).
* **Higher coding expectations for Indian Data Analysts:** Python is the #2 skill for Data Analysts in India (36.0%), outranking both Excel (34.6%) and Tableau (27.2%). In the US, Python drops to #4 (27.1%), trailing Excel (40.6%) and Tableau (28.5%).
* **Modern BI (Power BI) vs. legacy tools (SAS):** Indian Data Analyst postings feature both Tableau (27.2%) and Power BI (21.0%) in the top 5. In the US, Power BI misses the top 5 while SAS appears for both Data Analysts (19.5%) and Data Scientists (24.4%), reflecting stronger enterprise reliance on legacy analytics software.
* **Identical Data Engineering stack, different cloud concentration:** Both regions share the exact same top 5 Data Engineering skills (SQL, Python, AWS, Azure, Spark). However, US postings skew heavily toward AWS (42.8%) over Azure (32.3%) and Spark (32.0%), whereas Indian postings show nearly equal demand across Spark (37.5%), AWS (36.7%), and Azure (35.8%).
* **Statistical depth vs. cloud deployment in Data Science:** US Data Scientist roles place greater weight on statistical languages like R (44.2% vs. 32.6% in India) and SAS (24.4%). Conversely, AWS (19.4%) enters the top 5 for Indian Data Scientists, signaling closer overlap between modeling and cloud deployment.

## 2. How are in-demand skills trending for Data Analysts?

To find how skills are trending in 2023 for Data Analysts, I filtered data analyst positions and grouped the skills by the month of the job postings. This got me the top 5 skills of data analysts by month, showing how popular skills were throughout 2023.

View my notebook with detailed steps here: [Skills_Trend](Skills_Trend.ipynb).

### Visualize Data

```python

from matplotlib.ticker import PercentFormatter

df_plot = df_DA_US_percent.iloc[:, :5]
sns.lineplot(data=df_plot, dashes=False, legend='full', palette='tab10')

plt.gca().yaxis.set_major_formatter(PercentFormatter(decimals=0))

plt.show()

```

### Results

![Trending Top Skills for Data Analysts in the US](images/skills_trend_output.png)  
*Bar graph visualizing the trending top skills for data analysts in the US in 2023.*

### Insights:
- SQL remains the most consistently demanded skill throughout the year, although it shows a gradual decrease in demand.
- Excel experienced a significant increase in demand starting around September, surpassing both Python and Tableau by the end of the year.
- Both Python and Tableau show relatively stable demand throughout the year with some fluctuations but remain essential skills for data analysts. Power BI, while less demanded compared to the others, shows a slight upward trend towards the year's end.