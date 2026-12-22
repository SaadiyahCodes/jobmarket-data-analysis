# UAE Data Jobs: Comparing Technical Skill Demand Across Data Careers

## Project Overview

This project analyses technical skill requirements in UAE job postings across four career families:

- Data Analysis & Business Intelligence
- Data Engineering
- Data Science & Machine Learning
- Business Analysis

The goal is to understand which technical skills employers mention most frequently and how requirements differ between career paths.

The findings aim to help aspiring data professionals better understand the UAE job market and identify the skills and technologies commonly requested for different roles.

## Business Questions

1. Which technical skills are most frequently mentioned in UAE data-related job postings?
2. How do technical requirements differ across the four role families?
3. Which programming languages, databases, BI tools, cloud platforms and frameworks are most commonly requested within each family?
4. What skill combinations appear frequently in job descriptions?

## Dataset

The final dataset contains **192 job postings from 109 employers**, collected through the Headcount Labs API.

Of these postings, **186 contained usable job descriptions** for skill extraction.

The analysis covers job postings identified as having a UAE location. Results reflect the collected sample and should not be interpreted as a complete representation of all UAE employers or vacancies.

## Tools & Technologies

- Python — data collection, cleaning and analysis
- Pandas — data manipulation and exploratory data analysis
- Regular Expressions — skill extraction
- Tableau Public — data visualisation and dashboard development
- Git & GitHub — version control and project documentation

## Project Workflow

1. Research and evaluate potential job data sources.
2. Collect UAE job postings through a job data API.
3. Clean, standardise and deduplicate job records.
4. Classify postings into career families.
5. Develop a technical skills taxonomy and extract skill mentions.
6. Analyse skill prevalence, technology demand and differences between role families.
7. Build an interactive dashboard to communicate the findings.

## Dashboard

*Dashboard link to be added after publication.*

## Methodology

For details about data source selection, collection, cleaning, classification and skill extraction, see [METHODOLOGY.md](METHODOLOGY.md).

## Limitations

- The dataset represents collected job postings, not the entire UAE labour market.
- Job descriptions may vary in completeness and detail.
- Skill extraction is based on keyword matching, so context and intended proficiency are not always captured.
- A skill mention does not necessarily mean it is a mandatory requirement.
- Duplicate detection and role-family classification involved methodological decisions.

## Data Sources & Attribution

- Job data: [Headcount Labs](https://headcountlabs.com) — ODbL 1.0.
- Job locations: GeoNames — CC BY 4.0.
- Company details: © OpenStreetMap contributors and Overture Maps.

Job descriptions remain the property of their respective employers.

See [METHODOLOGY.md](METHODOLOGY.md) for further details.