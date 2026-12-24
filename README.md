## Data Analysis: UAE Data Jobs

### Project Overview

This project analyses **technical and soft skill** requirements in **UAE** job postings across four data career paths:

- Data Analysis & Business Intelligence
- Data Engineering
- Data Science & Machine Learning
- Business Analysis

The goal is to understand which technical skills employers mention most frequently and how requirements differ between career paths.

The findings aim to help aspiring data professionals better understand the UAE job market and identify the skills and technologies commonly requested for different roles.

<sub>**Power BI Dashboard - UAE Data Jobs**</sub> 
<br></br>
![Alt text](outputs/dashboard-overview.png)


### Business Questions

1. Which skills are most frequently mentioned in UAE data-related job postings?
2. How do requirements differ across the four data career pathways?
3. Which programming languages, databases, BI tools, cloud platforms and frameworks are most commonly requested in each career path?

### Dataset

The final dataset contains **192 job postings from 109 employers**, collected through the Headcount Labs API.

Of these postings, **186 contained usable job descriptions** for skill extraction.

The analysis covers job postings identified as having a UAE location. Results reflect the collected sample and should not be interpreted as a complete representation of all UAE employers or vacancies.

### Tools & Technologies

- Python — data collection, cleaning and analysis
- Pandas — data manipulation and exploratory data analysis
- Regular Expressions — skill extraction
- Power BI — data visualisation and dashboard development
- Git & GitHub — version control and project documentation

### Project Workflow

The project followed a structured data analytics workflow:

1. Collect UAE job postings through job-data APIs.
2. Explore the collected dataset and assess its completeness and quality.
3. Clean and standardise job records, including duplicate removal and location validation.
4. Classify job postings into the four defined career families.
5. Develop a skill taxonomy and extract skill mentions from job descriptions.
6. Calculate skill prevalence across the overall dataset and individual career families.
7. Develop an interactive Power BI dashboard to communicate the findings.

The analysis focused on the frequency of skill mentions across the job postings rather than differentiating between skills mentioned under mandatory requirements and nice-to-haves, to avoid regex complexity.

### Methodology

For details about data source selection, collection, cleaning, classification and skill extraction, see [METHODOLOGY.md](METHODOLOGY.md).

### Findings & Insights

1. **Technical Skill Demand across Data Career Paths**

Below are the percentages of job postings which asked for a technical skill / technology in their job description, broken down by each career path.

**Note:** Similar technologies are mentioned as an either-or option in job postings. For e.g.: most employers commonly ask for Power BI **or** Tableau. Professionals can aim to learn either one. The percentages show which ones are more commonly mentioned and used in companies in the UAE.

- **Data Analysis & BI**

<img src="outputs/top10tech-data-analysis.png" width="250" height="400"> 

Top technologies mentioned for this role are: SQL (73%), Python (56%), Excel (54%), Power BI (54%) and Tableau (41%).

- Data Science & ML

<img src="outputs/top10tech-data-science.png" width="250" height="400"> 

Top technologies mentioned for this role are: Python (81%), SQL (64%), PyTorch (38%), TensorFlow (38%) and AWS (36%).

- Data Engineering

<img src="outputs/top10tech-data-engineer.png" width="250" height="400">   

Top technologies mentioned for this role are: SQL (89%), Python (77%), ETL (63%), Microsoft Azure (43%) and Apache Spark (40%).

- Business Analysis 

<img src="outputs/top10tech-business-analysis.png" width="250" height="400"> 

Top technologies mentioned for this role are: Excel (27%), SQL (24%), Power BI (11%), Microsoft Azure (10%) and Tableau (8%).

**Takeaway:** SQL and Python are commonly asked across all technical data jobs, while Excel is the most demanded technical tool for Business Analysts.  
Having knowledge of cloud platforms and ERPs can add an edge to your portfolio, even if it is not mandatory for your role as a Data Scientist or Data Analyst.  
Whie big data tool experience like Airflow, Databricks and Azure are expected from data engineers, SQL comes up as the most demanded skill.

2. **Heatmap of Technical and Soft Skills**

This heatmap provides an overview of both technical and professional skills at a glance, and can be useful for data professionals to strategically mention the relevant skills on their resume. 

<img src="outputs/skills-heatmap.png" width="500" height="500">

Using color formatting on a matrix, the table simulates a heatmap. A darker yellow shows higher correlation of a skill with its demand for the given data role.

For e.g.: 
- Data Analysis & BI: SQL, Python, Excel, Statistical Analysis, Communication
- Data Science & ML: Machine Learning, Python, SQL, Statistical Analysis, Communication
- Data Engineering: SQL, Python, Data Quality, ETL, Microsoft Azure / AWS
- Business Analysis: Communication, Problem Solving, Excel, SQL, Leadership

**3. Technology Category Demand**

This treemap is a high-level analysis of what categories of technology were mentioned most by employers.  
**Note:** Categories overlap because a job posting can mention technologies from multiple categories.

<img src="outputs/tech-category.png" width="500" height="500">

Below is a reference table to understand how technologies were classified into categories (to keep the analysis consistent, a technology that can span multiple categories is kept in the most relevant one):

| Category | Technologies |
| --- | --- |
| Programming Languages | Python, R, Java, Scala, PySpark |
| Querying & Databases | SQL, PL/SQL, PostgreSQL, MySQL, SQL Server, Oracle Database, MongoDB |
| BI & Visualisation Tools | Power BI, Tableau, Excel, Looker, Qlik |
| Cloud Platforms | AWS, Microsoft Azure, Google Cloud |
| Data Engineering Tools | ETL, ELT, Apache Spark, Hadoop, Databricks, dbt, Apache Airflow, Azure Data Factory, Snowflake, Kafka |
| Development Tools | Git |
| Enterprise & Business Applications | SAP, Salesforce, Oracle ERP |

**4. Work Arrangement**

Below is a donut chart showing the work arrangement distribution amoing **79 job postings** which had mentioned the work location arrangement.


<img src="outputs/work-arrangement.png" width="320" height="200">

The distribution can vary based on available data, however, the general trend is that **onsite** work arrangement is the most common, followed by **hybrid** and then **remote**.

**5. Overall Market Composition**

Finally, the report covers an overview of job postings collected for each data role. This can help readers understand the context of the data volume and distribution that supports the analysis.

<img src="outputs/jobs-by-role.png" width="275" height="245"> 


### Limitations

- The dataset represents collected job postings, not the entire UAE labour market.
- Job descriptions may vary in completeness and detail.
- Skill extraction is based on keyword matching, so context and intended proficiency are not always captured.
- A skill mention does not necessarily mean it is a mandatory requirement.

### Future Improvements

- Increase the amount of job posting data collected through additional job-title searches, expanded geographic coverage or alternative data sources.
- Improve skill extraction using NLP to distinguish mandatory requirements from preferred qualifications and general mentions.
- Expand the skill taxonomy to capture additional tools, emerging technologies and industry-specific skills.
- Introduce periodic data collection to monitor changes in skill demand over time.

### Data Sources & Attribution

- Job data: [Headcount Labs](https://headcountlabs.com) — ODbL 1.0.
- Job locations: GeoNames — CC BY 4.0.
- Company details: © OpenStreetMap contributors and Overture Maps.

Job descriptions remain the property of their respective employers.

See [METHODOLOGY.md](METHODOLOGY.md) for further details.
