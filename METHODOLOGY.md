# Methodology

Detailed data analysis workflow for the UAE Data Jobs Analysis.

## Research Objective

>  What technical skills are UAE employers looking for across different data roles, and how do these requirements differ between career paths?

### Scope of Analysis

Job postings were grouped into four career paths, so different variations of the job title could be grouped meaningfully.

| Career Family | Included Job Titles |
| --- | --- |
| Data Analysis & BI | Data Analyst, BI Analyst, Business Intelligence Analyst, Reporting Analyst, Insights Analyst |
| Data Engineering | Data Engineer, Analytics Engineer |
| Data Science & ML | Data Scientist, Machine Learning Engineer |
| Business Analysis | Business Analyst, Business Systems Analyst |

Note: Business Analysis was retained as a separate career family to examine its technical requirements alongside more specialised data-oriented roles. The analysis does not assume that all Business Analyst positions are data-focused.

## 1. Data Source Research

Before collecting data, several potential sources were considered.

### Job datasets

Public datasets available through platforms such as Kaggle were explored. However, the datasets reviewed did not provide a sufficiently suitable collection of UAE-specific job postings for this analysis.

### Job APIs

Several job APIs were also considered. The main selection criteria were:

- Availability of sufficient UAE job postings.
- Access to full job descriptions rather than short snippets.
- Relevant job title and location information.
- Ability to collect multiple postings across different data roles.

**Headcount Labs** was selected as the primary data source because it provided the most suitable combination of UAE job postings, structured job information, and full job descriptions for the project's requirements.
Its limitation is that it does not cover a data for a span of a week (query the data to confirm).

**JSearch** provided job listings through RapidAPI but returned a relatively limited collection of job posting records for UAE Data Roles.
**Jooble** returned descriptions which were character-limited and would not be sufficient for extracting skill demand data.

## 2. Data Collection

Job postings were collected from the Headcount Labs API using Python and the `requests` library. API credentials and the base URL were stored in environment variables and loaded using `python-dotenv`.

The API search endpoint was queried using two main filters:

- **Country:** United Arab Emirates (AE)
- **Job title:** Individual titles associated with each of the four defined career families.

Each request could receive **up to 100 records**. Where additional results were available, the API's **cursor-based pagination** mechanism was used to retrieve subsequent pages. The cursor returned in each response was passed into the next request until no further cursor was available.

For **traceability**, each retrieved record was **tagged** with its originating search query and assigned role family. This made it possible to identify postings returned by multiple searches to help with data cleaning later.

The collected API responses were combined into a single dataset and saved in both **JSON and CSV** formats as the original collection.

Before conducting the full collection, **exploratory API requests** were used to inspect the **response structure and available fields**. This included examining job titles, employer names, descriptions, locations, posting identifiers and pagination metadata. Additional checks were performed to understand description completeness, location representation and potential duplicate records.

The initial combined collection contained **260 records**, representing 257 unique job IDs (job postings overlapping multiple data roles were repeated).

**Temporal Coverage**  
The collected job postings span approximately three months, from 7 September 2026 to 17 December 2026, covering 53 distinct posting dates.

Although this period provides an opportunity to explore changes in skill demand over time, a time-series analysis was not included in the primary scope of the project. The relatively short observation window and limited sample size of 192 postings would make it difficult to distinguish meaningful changes in skill demand.

## 3. Data Cleaning & Preparation

The initial collection contained 260 records.

### Initial Data Inspection
An initial inspection was performed to understand its structure:

- Reviewing the dataset dimensions and column names.
- Identifying missing values and calculating their percentages.
- Checking the number of unique job titles and employers.
- Examining job-description length statistics.
- Reviewing the distribution of postings across the four role families.
- Identifying repeated job IDs and potential duplicate records.

This initial assessment helped identify issues requiring further investigation before the dataset could be used for analysis.

The cleaning process involved:

1. Removing duplicate job IDs.
2. Identifying additional duplicates with matching or substantially similar titles, employers and descriptions.
3. Reviewing records with variations in titles or employer names to identify duplicate postings.
4. Standardising relevant fields, including employer names and location information.
5. Reviewing job titles to confirm their relevance to the study.
6. Assigning each posting to one primary role family.

The final dataset contained **192 postings from 109 employers**.

### Duplicate Identification and Removal

The records were reviewed to compare their titles, employers, descriptions, originating search queries and assigned role families. Duplicates occurred because the same posting could be returned by multiple job-title searches or multiple job platform sources.

**Job ID-based deduplication** was done by retaining only unique job IDs. **Content-based deduplication** was performed by removing records that had different job IDs but had the exact same job title, job description and employer name.

A posting initially retrieved under both Data Engineering and Data Science & ML search tags was assigned to Data Engineering after reviewing its job description.

The deduplication process reduced the initial collection of 260 records to 192 records.

### Missing Value Handling

Six postings did not contain usable job descriptions. These records were retained in the main dataset to preserve the overall job-market sample, but excluded from the skill extraction process because their descriptions could not be analysed.

This resulted in:

- 192 postings in the final cleaned dataset.
- 186 postings with usable descriptions for skill analysis.
- 96.9% description availability across the final dataset.

Two missing employer names were also investigated. Their employer identities were recovered from the available source information and standardised as Citi.

Missing values in other fields were not automatically replaced with assumed values. Where location details could not be established reliably, the information was left unavailable.

### UAE Location Extraction & Validation

The API returned location information as nested records. A custom Python function was developed to extract location details from the API response. The extracted values were then standardised to address inconsistencies in the source metadata. This included variations in emirate names, spelling, abbreviations and region codes.

After extracting and standardising the available information, cities and regions were mapped to their corresponding emirates. 

### Final Dataset Preparation

Job titles were reviewed across all four role families to assess whether the postings were relevant to the project's research scope. Random samples were reviewed, and AI was used to review a larger number of records. All 192 postings were retained in the final dataset.

**Main analysis dataset:**
Contained all 192 cleaned postings, including records without usable descriptions. It retained job IDs, job titles, employer name, role family and standardised location fields.

**Skill analysis dataset:**
Contained the 186 postings with usable descriptions. This dataset was used for the automated skill-extraction process.

The resulting datasets were saved as processed files in Pickle format to preserve their data types and structures for subsequent analysis.


## 4. Skill Classification and Extraction

### Skill Taxonomy
A skills taxonomy was developed to identify technical and professional requirements in job descriptions. The taxonomy contained 65 individual skills across eight categories:

- Programming languages
- Querying and databases
- BI and visualisation tools
- Data engineering and cloud
- Data science and machine learning
- Analytical methods and concepts
- Enterprise applications
- Soft and professional skills

Alternative names and common variations were defined for relevant skills to improve matching consistency.

### Skill Extraction 

Regular expressions were used to search the full job description. Word-boundary matching was used to reduce unintended matches, and was tested with a few samples to ensure it covers edge cases. For e.g.: avoid identifying 'SQL' from the word 'NoSQL'.

Each skill was recorded as a binary value for each posting: 1 if mentioned and 0 otherwise. Multiple mentions of the same skill in one description were counted only once.

The resulting matrix contained 186 job records and 65 skill indicators. It identifies whether a skill appears anywhere in the description, but doesn't distinguish between it being mandatory or preferred.

## 5. Exploratory Data Analysis

Exploratory data analysis was conducted in Python using Pandas, NumPy and Matplotlib visualization.

The analysis focused on:

- Overall skill prevalence.
- Skill prevalence within each role family.
- Technical technology demand by role family.
- Common skill combinations.
- Employer concentration.
- Geographic distribution of collected postings (limited as most postings were in Abu Dhabi and Dubai).
- A sensitivity comparison between posting-weighted and employer-weighted skill prevalence.

1. **Overall Skill Prevalence** was calculated as the percentage of usable job descriptions that mentioned a particular skill.

2. **Skill Prevalence by Career Family** was calculated separately with a denominator of the number of postings for that specific data career family. 
Business Analysis has 63 postings, Data Analysis & BI has 41, Data Engineering has 35 and Data Science & ML has 47 postings.

The results were explored using grouped summaries, horizontal bar charts and a heatmap.

<img src="outputs/eda-heatmap.png" width="500" height="250">

3. **Technology Demand Analysis** was developed to examine demand for technical tools and platforms, separately from soft skills.
This technology taxonomy was refined during Power BI to provide a more focused list of technical tools, and hence serves a primary version of this analysis.

<img src="outputs/eda-tech-demand.png" width="600" height="400">

4. **Employer Concentration**
Employer representation was examined to understand whether the collected dataset was concentrated among a small number of companies.

The analysis identified the number of postings associated with each employer and calculated the share contributed by the ten most frequently represented employers.

The ten largest contributors accounted for 56 of the 192 postings (29.2%), which was considered when interpreting the overall results.

5. **Employer Weighted Sensitivity Analysis**

An employer-weighted comparison was done where skill prevalence was first calculated within each employer and then averaged across employers. This gave each employer equal weight regardless of the number of postings it contributed.

The difference was not significant, so posting-weighted prevalence, where each job posting was considered equally in the calculation, was used in the final dashboard.

6. **Skill Co-occurence**

Skill co-occurrence was explored to identify skills that were frequently mentioned together within the same job descriptions.

<img src="outputs/eda-skill-pairs.png" width="300" height="250">

This analysis was used to investigate potential relationships between commonly requested skills, but was not included in the final dashboard.

## 6. Power BI Dashboard

### Data Import & Modelling
The main job analysis dataset contained the 192 cleaned postings, including job information, role-family classifications, location fields and extracted skill indicators.

Separate analytical tables were created for skills and technologies by referencing the main dataset and unpivoting the binary skill columns. This allowed individual skills and technologies to be used as dimensions in Power BI visuals.

A separate job-emirate bridge table was also imported to support geographic analysis of postings associated with one or more emirates.

Relationships were established using the job identifier (job_id).

### Measures and Calculations
DAX measures were developed to calculate key metrics dynamically in response to report filters and slicers.

These included:
- Total number of job postings.
- Number of unique employers.
- Number of unique technologies.
- Skill prevalence by career family.
- Technology prevalence by career family.
- Technology-category prevalence.

### Dashboard Structure
The final report contains a:

**Job Market overview**
- KPI Cards for total job postings, number of employers, number of technologies analyzed.
- Distribution of postings across emirates and data roles.
- Donut Chart for Distribution of available work arrangements.
- Table for Most frequently represented employers.

**Skill Analysis**
- Horizontal Bar Chart for Overall skill prevalence (tech + soft skils).
- Comparison of technology skills demanded across different roles using conditional formatting of colors in a Matrix.
- Interactive filtering by data role family or technology category using Slicers.
- Technology categories most to least commonly mentioned in job postings using a Treemap.

## 7. Limitations and Considerations

- **Coverage:** The findings describe the collected sample, not every job vacancy or employer in the UAE.

- **Search and API Bias:** Search terms, job-title selection and API availability may influence which postings are retrieved and included.

- **Duplicate Removal:** Some duplicate records required manual review and judgement.

- **Sample Composition:** Employers contributing multiple postings have greater influence on posting-weighted results, although sensitivity analysis showed relatively small differences.

- **Keyword Matching:** The extraction method identifies skill mentions but does not fully interpret their context, importance or expected proficiency level.

- **Taxonomy Scope:** The predefined skill taxonomy may not capture every relevant skill, alternative terminology or emerging technology.

- **Geographic Representation:** Most postings with identified emirates were concentrated in Dubai and Abu Dhabi, limiting meaningful comparisons with other emirates.

- **Temporal Coverage:** The collection period was relatively short (September–December 2026), so the findings should not be interpreted as long-term hiring trends.