\# Shrinking access to maternity care in France (2013–2024)



!\[Python](https://img.shields.io/badge/Python-3.11%2B-blue)

!\[Status](https://img.shields.io/badge/Status-Completed-brightgreen)

!\[License](https://img.shields.io/badge/License-MIT-lightgrey)

!\[Tableau](https://img.shields.io/badge/Dashboard-Tableau%20Public-orange)



A territorial data analysis of maternity unit closures and their impact on healthcare access across French departments.



\## Interactive dashboard



\[View the Tableau Public dashboard]\[https://public.tableau.com/views/NationalOverview\_17773073079640/D4?:language=fr-FR\&:sid=\&:redirect=auth\&:display\_count=n\&:origin=viz\_share\_link]



\## Dashboard preview



!\[Dashboard preview](outputs/figures/dashboard\_preview.png)



\## Project overview



This project analyzes the decline of maternity unit availability in France between 2013 and 2024.



The analysis combines maternity unit counts, population data, and geographical boundaries to assess whether closures affect all departments equally, and whether absolute losses reflect actual changes in access to care.



The project focuses on public health accessibility, territorial inequalities, and population-adjusted indicators.



\## Key questions



\- How has the number of maternity units evolved in France between 2013 and 2024?

\- Which departments experienced the largest absolute losses?

\- Which departments experienced the strongest decline in access when adjusted for population?

\- Do absolute losses and access decline tell the same story?

\- Where are the main territorial disparities located?



\## Key findings



\- France lost approximately 16% of its maternity units between 2013 and 2024.

\- The decline is continuous, with some years showing stronger contractions.

\- Absolute losses do not fully capture the impact on access to care.

\- Population-adjusted indicators reveal stronger territorial disparities.

\- Some departments combine low current availability with continued decline, suggesting increasing pressure on local access to maternity care.





\## Methodology



The analysis follows a structured workflow:



1\. Data preparation  

&#x20;  Integration and cleaning of maternity unit data, population statistics, and administrative boundaries.



2\. Exploratory analysis  

&#x20;  Analysis of national trends and department-level distributions.



3\. Access indicators  

&#x20;  Calculation of maternity units per 100,000 inhabitants to assess access to care.



4\. Closure analysis  

&#x20;  Measurement of net losses between 2013 and 2024 and comparison with access indicators.



5\. Temporal analysis  

&#x20;  Construction of index base 100 (2013 = 100) to compare trajectories across departments.





\## Main indicators



\- \*\*nb\_maternites\*\*: number of maternity units per department and year  

\- \*\*population\*\*: total population per department  

\- \*\*maternites\_pour\_100k\_hab\*\*: maternity units per 100,000 inhabitants  

\- \*\*net\_loss\_2013\_2024\*\*: difference in number of units between 2013 and 2024  

\- \*\*ratio\_change\_2013\_2024\*\*: change in maternity availability per 100,000 inhabitants  

\- \*\*index\_100\*\*: relative evolution index (2013 = 100 baseline)

 


\## Data availability

Raw data files are not included in this repository due to file size and licensing constraints.

They should be placed locally in:
data/raw/


\## Repository structure



```text

maternity-care-access-france/



│── README.md

│── requirements.txt

│── .gitignore

│── LICENSE

│

├── data/

│   ├── raw/        # Not included: raw files are too large

│   ├── clean/      # Cleaned analytical datasets

│

├── notebooks/

│   ├── 01\_data\_preparation.ipynb

│   ├── 02\_eda.ipynb

│   ├── 03\_analysis\_closures.ipynb

│

├── outputs/

│   ├── figures/    # Exported charts and dashboard preview

│   ├── tables/     # Exported analytical tables

```



\## Author



Chloé Auberger 



\- LinkedIn: https://www.linkedin.com/in/chloeauberger 

\- GitHub: https://github.com/chloe-abg-data

\- Tableau Public: https://public.tableau.com/app/profile/chloe.auberger

