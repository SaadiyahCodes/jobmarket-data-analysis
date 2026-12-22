# Methodology

## 1. Data Source Research

Before collecting data, several potential sources were considered.

### Job datasets

Public datasets available through platforms such as Kaggle were explored. However, the datasets reviewed did not provide a sufficiently suitable collection of UAE-specific job postings for this analysis.

### Job APIs

Several job APIs were also considered. The main selection criteria were:

- Availability of UAE job postings.
- Access to full job descriptions rather than short snippets.
- Relevant job title and location information.
- Ability to collect multiple postings across different role families.

**Headcount Labs** was selected because it provided the most suitable combination of UAE job data and full job descriptions for the project's requirements.

## 2. Data Collection

Job postings were collected using the Headcount Labs API, with the country filter set to the United Arab Emirates.

Searches were conducted across four predefined role families:

- Data Analysis & BI
- Data Engineering
- Data Science & ML
- Business Analysis

Multiple job titles were searched within each family to broaden coverage.

Pagination was used to retrieve available results, and the collected records were combined into a single dataset.

## 3. Data Cleaning

The initial collection contained 260 records.

The cleaning process involved:

1. Removing duplicate job IDs.
2. Identifying additional duplicates with matching or substantially similar titles, employers and descriptions.
3. Reviewing records with variations in titles or employer names to identify duplicate postings.
4. Standardising relevant fields, including employer names and location information.
5. Reviewing job titles to confirm their relevance to the study.
6. Assigning each posting to one primary role family.

The final dataset contained **192 postings from 109 employers**.

Of these, 186 had usable job descriptions for the skills analysis.

## 4. Skill Classification and Extraction

A skills taxonomy was developed to identify technical and professional requirements in job descriptions.

The taxonomy covered areas such as:

- Programming languages
- Querying and databases
- BI and visualisation tools
- Data engineering and cloud
- Data science and machine learning
- Analytical methods and concepts
- Enterprise applications
- Soft and professional skills

Regular expressions were used to identify predefined skill names and their alternative terms within job descriptions.

Each skill was recorded as a binary value for each posting: 1 if mentioned and 0 otherwise. Multiple mentions of the same skill in one description were counted only once.

## 5. Exploratory Data Analysis

The analysis focused on:

- Overall skill prevalence.
- Skill prevalence within each role family.
- Technical technology demand by role family.
- Common skill combinations.
- Employer concentration.
- Geographic distribution of collected postings (limited as most postings were in Abu Dhabi and Dubai).
- A sensitivity comparison between posting-weighted and employer-weighted skill prevalence.

Skill prevalence was calculated as the percentage of usable job descriptions within the relevant group that mentioned a particular skill.

## 6. Limitations and Considerations

- The findings describe the collected sample, not every job vacancy or employer in the UAE.
- Search terms and API availability may influence which postings are included.
- Duplicate removal involved some manual judgement.
- Keyword matching identifies mentions rather than the context, importance or proficiency level associated with a skill.
- Job descriptions may include skills in company introductions or preferred qualifications, not only mandatory requirements.
- Employers with multiple postings may have greater influence on posting-weighted results.