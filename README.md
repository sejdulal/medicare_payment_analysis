# medicare_payment_analysis
Statistical analysis of how Medicare providers' charges compare with what Medicare actually pays, and how this differs by provider type and care setting. 
My role: Ran the analyses (two-way ANOVA and chi-square test) for research question 2 & 3 and presented those results along with the conclusion. 

Data: 
Source: https://data.cms.gov/provider-summary-by-type-of-service/medicare-physician-other-practitioners/medicare-physician-other-practitioners-by-provider-and-service 
Year: 2024
Raw data is not included in this repo because of file size. 

Research Questions:
1) Does Medicare pay a different amount for the same procedure in facility and office settings?
2) Does charge markup (submitted charge ÷ Medicare payment) differ by provider type and care setting, and do those two factors interact? (two-way ANOVA)
3) Are high-markup services more common in one care setting (facility vs. office) than the other? (chi-square test of independence)

Methods: 
Data cleaning and feature creation in SAS (PROC SQL, DATA step)
Two-way ANOVA (PROC GLM) with post-hoc comparisons
Chi-square test of independence (PROC FREQ) 
Significance level: alpha= 0.05

Tools: SAS

Team: Sejal, Shreya, Tajwar, Univeristy of Texas at Arlington, ASDS 5301, Fall 2026. 
