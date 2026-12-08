# Hi there, I'm Ran Tao! 👋

I am building toward a career in **Applied Data Science** and **Quantitative Research**,  with an interest in applying data-driven approaches to challenges related to ***housing***,  ***mobility***, ***aging***, and the ***built environment***.

## About Me

With an academic background in Social Gerontology and Urban Planning, I'm interested in applying data science and quantitative research methods to better understand urban and social challenges and support evidence-based decision-making. My research interests include:

- **Housing Affordability & Policy:** How policy mechanisms like public-private partnerships, subsidies, and development incentives impact housing affordability and rent burden dynamics.

- **Urban Mobility & Economic Circulation:** How regional transit networks connect neighborhoods, business districts, and employment centers to strengthen economic connectivity and circulation across metropolitan regions.

- **Livable Communities & the Built Environment:** How public-private partnerships can improve neighborhood livability by expanding housing affordability, walkability, physical accessibility, and the public realm for all ages.


## Education

- M.S. Urban Planning and Policy, Northeastern University
- M.A. Aging Services Management, University of Southern California
- B.A. University of California, Irvine


## Skills & Tools

**Languages & GIS:** R, SQL, ArcGIS

**R Packages:** `dplyr`, `tidyr`, `ggplot2`, `faraway`, `lmtest`, `sandwich`, `clubSandwich`, `glmnet`, `caret`, `ranger`, `e1071`, `WeightedROC`, `stargazer`, `RSQLite`, `dbplyr`, `sf`

**Statistical & Machine Learning Methods:**

* **Regression & Regularization:** Multiple Linear & Logistic Regression, Quadratic, Interaction & Categorical Modeling, Ridge, Lasso, and Elastic Net.
  
* **Supervised & Unsupervised Machine Learning:** Support Vector Machines (SVM), Gaussian Naive Bayes, Random Forest, Principal Component Analysis (PCA), K-Means, Hierarchical Clustering.
  
* **Inference, Experimentation & Validation:** Hypothesis Testing, A/B Testing, K-Fold Cross-Validation, Classification Evaluation (ROC/AUC), Multicollinearity Diagnostics (Variance Inflation Factor), Heteroskedasticity Diagnostics (Robust/Clustered Standard Errors).


## My Portfolio 

My work features applied data science projects focused on housing, mobility, and urban issues.

Here are my projects:

### 1. [Aging in Place: MA Older Adult Person–Environment Fit Analysis (2020–2024)](https://github.com/rantao-ds/MA-Aging-In-Place-Analysis-2020-2024) 

> #### Technical Highlights

- Wrangled 309,547 Census PUMS microdata records (IPUMS ACS 2024 5-year estimates) for Massachusetts into an analytical sample of 76,899 older adults (65+), categorized into three generational cohorts: Greatest Generation, Silent Generation, and Baby Boomers. Applied personal survey weights (PERWT) for population-level analysis.

- Referenced Lawton's Person–Environment (P–E) Fit framework (B = f(P, E, P × E)) and incorporated Financial Security (F) as an additional dimension, organizing variables into three analytical frameworks for exploratory data analysis (EDA):
    
    - Environmental Factors (E): Community Dwelling, Housing Tenure, Living Arrangements.  


    - Personal Functional Capacity (P): ADL, IADL, Cognitive, and Sensory Limitations.


    - Personal Financial Security (F): Federal Poverty Level (FPL), Medicare, Medicaid, Support Income, and Family Financial Support.


- Created spatial gradient maps in ArcGIS Online using IPUMS ACS and NHGIS data to identify vulnerable older adult populations and their geographic distribution. Integrated HUD Section 202 property locations and unit supply to examine their geographic relationship with population vulnerability.


> #### Key Findings

- *Baby Boomers Reshape the Aging Population*: With the first Baby Boomers having entered the 65+ age group only about a decade ago, this generation already accounts for 67.4% of Massachusetts' older adult population. Nationally, this cohort will continue to reshape the aging population as more Baby Boomers reach older ages.

- *Physical Limitations (P) Increase with Age*: ADL and other physical limitations become increasingly prevalent across older generations. While not all Baby Boomers and Silent Generation adults experience these limitations, nearly everyone in the Greatest Generation has at least one physical limitation, especially among women.

- *Environmental Factors (E) Matter for Aging in Place*: While age-related physical limitations are part of the aging process, environmental factors such as housing tenure may shape older adults' experiences. Among Baby Boomers and the Silent Generation, homeowners have a lower share of individuals with ADL limitations and a lower average number of physical limitations than renters.

- *Low-Income Renters and Older Adults Living Alone Face Greater Vulnerability*: Among low-income older adults (below 200% FPL, with over 70% of income from public support) who have ADL limitations, renters represent the largest share across housing tenure groups, while people living alone represent the largest share across living arrangement groups in all three generational cohorts. 

- *Gaps in Supportive Housing Supply*: While Section 202 properties with a high proportion of assisted units are extremely limited, many existing properties are nearly fully occupied. Additionally, these properties are unevenly distributed across Massachusetts, highlighting potential geographic gaps between older adult vulnerability and existing supportive housing resources.
  

### 2. [Rethinking the Housing–Commute Trade-Off: LA Renter Analysis (2015–2024)](https://github.com/rantao-ds/LA-Renter-Housing-Commute-Analysis-2015-2024)

> #### Technical Highlights

- Wrangled 989,530 Census PUMS microdata records (IPUMS ACS 2019 & 2024 5-year estimates) for Los Angeles County into an analytical sample of 120,505 stable working renters, applying personal survey weights (PERWT) for population-level analysis.
    
- Engineered four household classifications based on living arrangements (Single, Roommate-only, Family-only, and Mixed) with custom rent-burden formulas tailored to each household structure.
  
- Established two analytical frameworks for EDA and modeling: Group One (individual-level nonfamily renters) and Group Two (household-level family renters).

- Applied unsupervised K-Means clustering to identify the main socioeconomic characteristics and trade-off patterns across both analytical frameworks.
  
- Applied supervised Logistic Regression using the "30/30 Dual-Burden" classification target to identify key socioeconomic predictors of dual-burden risk, evaluating performance using both unweighted and survey-weighted AUC.


> #### Key Findings

- *Shift in the Classic Trade-Off*: Across both analytical frameworks, commute times remain structurally consistent around 30 minutes regardless of income. The trade-off is not about exchanging longer commutes for cheaper housing, but rather how living arrangements, the number of working earners, and dependent children shape renters' housing cost burdens within that fixed 30-minute radius.
  
- *The "Privacy Tax" on Living Alone*: Single renters pay a clear premium to maintain their own space, dedicating a larger share of their income to housing than any other group. Barely half of single-person households (53.6%) fall into the affordable category (rent burden < 30%), and they are the only group whose average rent burden crosses the 30% threshold (at 33.3%). In contrast, all other living arrangements average below 30%, with the large majority of households maintaining affordable rent by sharing housing costs with roommates or family.
  
- *Who Faces the Greatest Burden*: Using the 30/30 measure (>30% rent burden and >30-minute commute), the renters most likely to experience this dual burden are low-income workers, public transit riders, and single-earner families with dependent children. In contrast, having multiple working adults in the household provides the strongest protection against this combined financial and commuting strain.


### 3. [Seattle Airbnb: Short-Term and Long-Term Rental Analysis (2021–2023)](https://github.com/rantao-ds/Seattle-Airbnb-Listings-Analysis-2021-2023)

> ####  Technical Highlights 

- Wrangled raw Airbnb listing data by removing hotel rooms, inactive properties, and missing values, retaining an analytical sample of 4,891 active listings from 2021 to 2023.

- Structured listings into Short-Term (30 nights or fewer) and Long-Term (>30 nights) datasets based on the Seattle Municipal Short-Term Rental Ordinance threshold.
  
- Engineered custom operator features: classified short-term listings by municipal compliance status (legal, violation, unlicensed) and categorized long-term operators as corporate vs. residential by identifying professional property management companies (e.g., Blueground, Zeus).

- Estimated listing turnover rates using the Inside Airbnb "San Francisco Model", building two segmented multiple linear regression models (R² = 0.722 for short-term and R² = 0.830 for long-term), with model diagnostics including VIF tests for multicollinearity and robust standard errors for heteroskedasticity.

- Created spatial maps and heatmaps in ArcGIS to examine the overall distribution of stay types, short-term compliance and price patterns, and long-term host types and monthly rates across Seattle's neighborhoods.

> ####  Key Findings

- *STR Licensing Compliance*: Approximately 86% of short-term listings comply with Seattle's two-unit licensing rules. Statistical modeling and EDA show that compliance status has little impact on nightly pricing or turnover, suggesting that non-compliant listings have little influence on observed market prices.

- *Corporate vs. Residential Hosts*: In the long-term market, corporate operators offer more standardized monthly pricing that rarely exceeds $7,500. In contrast, residential listings show a much wider price spread, featuring larger homes or scenic neighborhood settings with occasional high-end outliers crossing $10,000 per month.
  
- *Turnover & Location Patterns*: Econometric modeling reveals different turnover patterns across the two markets. In the short-term market, booking frequency is strongly associated with price and downtown convenience. In the long-term market, neighborhood location and price play only limited roles in turnover, which is instead primarily associated with host type, with residential listings turning over significantly faster than corporate-managed properties.
  

### 4. [DC Capital Bikeshare: Ridership Analysis (2021–2023)](https://github.com/rantao-ds/DC-Capital-Bikeshare-Analysis-2021-2023)

> #### Technical Highlights 
- Wrangled 16,086,672 raw Capital Bikeshare trip records down to an analytical dataset of 9,451,314 rides across three complete years (2021–2023) by filtering invalid durations and applying the 24-hour rental agreement limit.

- Merged 9.45 million individual trip records with local daily weather data. Engineered calendar features (weekend status, month) and trip behavioral features (pickup windows, duration, return timing, and trip pattern) for exploratory analysis.
  
- Aggregated trips into 1,095 daily observations to estimate multiple linear regression, quadratic, and interaction models. Tested coefficient stability across Ridge, Lasso, and Elastic Net regularization.
    
- Created spatial heatmaps in ArcGIS Online overlaid with D.C. Metro lines, Metro stations, and city boundaries to visualize ridership hotspots across user types, weekdays versus weekends, and pickup windows.
  
> #### Key Findings
- *Commuter Corridors vs. Sightseeing Loops*: Members (60.5% of rides) use bikeshare for everyday transportation, primarily taking short point-to-point trips (averaging under 10 minutes) that connect residential neighborhoods to employment hubs like K Street and Navy Yard. In contrast, casual riders use the service for leisure, riding longer durations in loop patterns around the National Mall.
  
- *Non-Linear Weather Response*: Quadratic regression modeling (R² = 0.651) shows that weather relationships are non-linear rather than strictly linear. Daily ridership increases with temperature until reaching a peak at 25.7°C (78°F), after which extreme summer heat and rainfall suppress riding demand.

- *Post-Pandemic Demand Recovery*: Total annual ridership grew by 57.2% between 2021 and 2023. Weekday casual ridership growth doubled member growth, consistent with a recovery in business travel and regional tourism.




## Code Samples
If you are interested in accessing code samples from any of my projects, please feel free to [submit a request](https://docs.google.com/forms/d/e/1FAIpQLScOptKd_NNhex9rYoXn4YPPKk992_-oyHJ-mGSck2Oq-tRXAg/viewform?usp=publish-editor).
