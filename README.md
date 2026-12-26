Economic Analysis of Gender Performance Gaps in Tanzania's 2026 Standard Four National Assessment (SFNA)

An end-to-end data engineering and econometric research pipeline analyzing 1,590,772 Standard Four candidates (826,715 girls and 764,057 boys) across 20,975 primary schools, 184 councils, and 26 regions of Tanzania Mainland from the 2026 NECTA SFNA results.

📊 Key Empirical Findings


1. Subject Specialization by Age 9–10 (20,933 Co-Educational Schools)

Within the exact same classrooms, girls and boys exhibit statistically significant divergence across quantitative versus language domains:

Subject	Girls' Mean GPA	Boys' Mean GPA	Within-School Gap (F − M)	\(t\)-Statistic
English Language
	2.3332	2.2429	+0.0904	+37.96
Kiswahili
	3.6455	3.5885	+0.0570	+20.27
Historia ya TZ & Maadili
	2.8084	2.8510	−0.0426	−15.17
Overall Average Grade
	2.9488	2.9940	−0.0453	−22.71
Hisabati (Mathematics)
	2.6586	2.7257	−0.0671	−24.22
Jiografia & Sanaa
	2.6579	2.7276	−0.0698	−29.20
Sayansi (Science)
	2.7292	2.8128	−0.0836	−29.46

1. Subject Specialization by Age 9–10 (20,933 Co-Educational Schools)Export to Sheets

2. Classroom Overcrowding Disproportionately Penalizes Girls

• Region Fixed-Effects OLS regressions (with standard errors clustered at the 184-council level) confirm that larger cohort sizes reduce performance for all students, but the interaction term (Female × Log_Cohort_Size) reveals an additional, statistically significant penalty for girls in Mathematics (\(\beta = -0.0264, p = 0.0011\)).

3. The Rural–Urban & Regional Gradient

• Urbanization Effect: Moving from a Rural District Council (DC) to an Urban Council (MC/CC/TC) shrinks the Mathematics gender gap by 68% (−0.0249 vs. −0.0785 GPA points).
• Regional Leaders vs. Laggards: Girls outperform boys overall in Kilimanjaro, Arusha, Iringa, and Njombe, whereas steep female deficits persist in Geita, Rukwa, Katavi, Kigoma, and Mara.

4. Oaxaca–Blinder Decomposition (Mathematics)

• Decomposing the within-school Hisabati gap (0.0665 GPA points) shows that 99.7% (0.0663) is driven by unexplained structural and behavioral factors rather than school-level resource endowments (0.3%)—pointing toward asymmetric domestic chore burdens, time allocation, and early classroom pedagogy.

🛠️ Repository Structure & Pipeline

Show Code
Download diagram SVG

Methodology Overview

1. Concurrent Web Scraping (requests, BeautifulSoup, ThreadPoolExecutor): Crawls the 2026 NECTA SFNA portal (Region → Council → School) and parses individual candidate subject grades (A–E) disaggregated by sex (F/M).
2. Feature Engineering (pandas, numpy): Converts NECTA letter grades into continuous 5-point GPAs (A=5 to E=1), calculates paired within-school gender gaps, and builds institutional controls (Is_Urban_Council, Log_Cohort_Size, and a score-independent Name_Private_Proxy).
3. Econometric Modeling (statsmodels, scipy): Estimates paired \(t\)-tests, Region Fixed-Effects interaction models with council-clustered standard errors, and two-fold Oaxaca–Blinder decompositions.
4. Macroeconomic Integration (NBS Tanzania): Merges official regional Basic Needs Poverty Rates (Household Budget Survey) and demographic indicators (2022 Population and Housing Census).

🚀 How to Reproduce

1. Click the Open in Colab badge at the top of this README (or clone the repository locally).
2. (Optional) Update the repository name in the badge URL above if your GitHub repo uses a different slug than necta-sfna-2026-econ-analysis.
3. Run the cells sequentially. Note that scraping all 20,975 school pages takes ~10 minutes; intermediate checkpoints are automatically saved to Google Drive.

📚 Data Sources

• Exam Microdata: National Examinations Council of Tanzania (NECTA 2026 SFNA Portal)
• Macroeconomic & Demographic Indicators: National Bureau of Statistics (NBS Tanzania) – Household Budget Survey (HBS) & 2022 Population and Housing Census (PHC)
