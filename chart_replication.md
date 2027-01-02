### Project Chart Replication

#### **Chart 1: Thames Water supplies the largest population with drinking water**

Summary: *Created an LSOA-Company Lookup table to match LSOAs/population estimates to water company location*
##### Sources
1.  [Water Company Boundaries](https://www.streamwaterdata.co.uk/datasets/ef5f5968a9ee449d8373baf8be7237ea/about) Stream Water Data Platform Convert GeoJSON to TopoJSON using Mapshaper.
2.  [2021 LSOA population-weighted centroids](https://www.data.gov.uk/dataset/fd25915d-e22e-4de5-b868-a7c69d20c2de/2021-lower-layer-super-output-area-population-weighted-centroid) National Data Library / Office for National Statistics (ONS) Download original Excel file from the link above.
3.  [LSOA population estimates (Accredited official statistics)](https://www.ons.gov.uk/peoplepopulationandcommunity/populationandmigration/populationestimates/datasets/lowersuperoutputareamidyearpopulationestimatesnationalstatistics) Office for National Statistics (ONS) Too large to host on GitHub: download **(Mid-2025 including revised mid-2022 to mid-2024 (Dec 2026) edition of this dataset)** Excel file from the link above.

##### Files : [Population Codebooks & CSVs (Github)](https://github.com/sfeirs/sfeirs.github.io/tree/main/project_data/population_data)

- Water Company Boundaries: [water\_companies\_area\_served.json](https://github.com/sfeirs/sfeirs.github.io/blob/main/project_data/maps/water_companies_area_served.json)
- LSOA-Company Lookup: [LSOA\_Company\_Lookup.ipynb](https://github.com/sfeirs/sfeirs.github.io/blob/main/project_data/population_data/LSOA_Company_Lookup.ipynb) (matches LSOA & population estimates to water company )
- Company-Population Panel: [company\_centroids\_population.ipynb](https://github.com/sfeirs/sfeirs.github.io/blob/main/project_data/population_data/company_centroids_population.ipynb) (joins population to water company with lon/lat from water company boundary file)
- Chart : [water\_companies\_population\_map.json](https://github.com/sfeirs/sfeirs.github.io/blob/main/project_data/maps/water_companies_population_map.json) (Vega-Lite)
##### Notes
*   58 LSOAs fell outside water supply boundaries. These were assigned to the closest supply area/nearest edge, not the center of the area.
*   Independent water companies are filtered out in the chart file, not in the TopoJSON, so the original file keeps every company’s boundary.

#### **Chart 2: 12 out of 19 areas fail to reach Ofwat leakage targets in 2025-26**

Summary: *Look at water company performance commitments, leakage*

##### Sources
1.  [Water Company Operational Performance Report 2025-26](https://www.ofwat.gov.uk/publication/data-for-the-water-company-operational-performance-report-2025-26/) Ofwat (the Water Services Regulation Authority)

##### Files : [Leakage Codebooks & CSVs (Github)](https://github.com/sfeirs/sfeirs.github.io/tree/main/project_data/leakage_data)
- Target Leakage notebook: [target_leakage_data_clean.ipynb](https://github.com/sfeirs/sfeirs.github.io/blob/main/project_data/leakage_data/target_leakage_data_clean.ipynb)
- CSV: [leakage_targets_final_long.csv](https://github.com/sfeirs/sfeirs.github.io/blob/main/project_data/leakage_data/leakage_targets_final_long.csv)
- Chart: [leakage_target_chart.json](https://github.com/sfeirs/sfeirs.github.io/blob/main/project_data/leakage_data/leakage_target_chart.json) (Vega-Lite)
##### Notes
*  Positive values in the data are shown as negative (leakage reduction) in the chart to mean less leakage. Negative values in the data are shown as positive to show there was more leakage.
*  In the dataset, a positive value means the company reduced leakage by X amount. In the chart, this value is reversed for a more intuitive approach. The chart turns the positive values in the dataset to negative , to visually show leakage reduction. Negative values in the dataset are shown as positive values in the chart to illustrate an increase in leakage.

#### **Chart 3: Thames Water leaks the most per km of mains**

Summary: *Standardized leakage per company by network size for comparison*
##### Sources
1.  [Water Company Operational Performance Report 2025-26](https://www.ofwat.gov.uk/publication/data-for-the-water-company-operational-performance-report-2025-26/) Ofwat (the Water Services Regulation Authority) "Mains Renewals" Excel sheet.
2.  [Leakage Dataset - November 2025](https://www.ofwat.gov.uk/publication/leakage-dataset-november-2025/) Ofwat (the Water Services Regulation Authority) Renamed original Excel download to "leakage-data-trend-ofwat.xlsx" in standardization\_values\_main\_renewals.ipynb

##### Files: [Standardize Leakage Codebooks & CSVs (Github)](https://github.com/sfeirs/sfeirs.github.io/tree/main/project_data/standardize_leakage)

- Leakage wide codebook: [leakage\_wide\_code.ipynb](https://github.com/sfeirs/sfeirs.github.io/blob/main/project_data/standardize_leakage/leakage_wide_code.ipynb) (builds leakage\_wide.csv to be used in map)
- Standardize Leakage codebook: [standardization\_values\_main\_renewals.ipynb](https://github.com/sfeirs/sfeirs.github.io/blob/main/project_data/standardize_leakage/standardization_values_main_renewals.ipynb) (standardizes leakage values to account for network sizes)
- Chart: [link chart](link) (Vega-Lite)
##### Notes
* Used the "Total length of potable mains, km" table in "Mains Renewals" sheet from Water Company Operational Performance Report 2025-26.
* Merged leakage data and Mains Renewals data on company and year. Each company's leakage and mains length is matched for the same year, using "inner" keeps only the company-years that are present in both datasets (2011-12 to 2024-25).
* Calculated leakage per km: Ml/d \* 1,000 to convert megalitres to cubic meters. Divided by km of mains gives cubic meters lost per km of pipe per day. This was done to standardize the leakage data in relation to the water company's size for better comparison, as some companies are much larger in network size than others.


#### **Chart 4: Potable mains network has grown faster than it has been renewed**

Summary: *Intentions are to show the growth of the Total length of potable mains, km per year vs. the increase in length of potable mains renewed (excludes relining), km in England and Wales, per year*

##### Sources
1.  [Water Company Operational Performance Report 2025-26](https://www.ofwat.gov.uk/publication/data-for-the-water-company-operational-performance-report-2025-26/) Ofwat (the Water Services Regulation Authority) "Mains Renewals" Excel sheet.
##### Files: [Mains renewal growth Codebooks & CSVs (Github)]([link](https://github.com/sfeirs/sfeirs.github.io/tree/main/project_data/mains_renewal_rate_data))

- Mains renewal network growth codebook: [mains_renewal_network_growth.ipynb](https://github.com/sfeirs/sfeirs.github.io/blob/main/project_data/mains_renewal_rate_data/mains_renewal_network_growth.ipynb) 
- CSV: [national_mains_growth_renewal.csv](https://github.com/sfeirs/sfeirs.github.io/blob/main/project_data/mains_renewal_rate_data/national_mains_growth_renewal.csv)
- Chart: [national_mains_growth_renew.json](https://github.com/sfeirs/sfeirs.github.io/blob/main/project_data/mains_renewal_rate_data/national_mains_growth_renew.json) (Vega-Lite)
##### Notes
- Net network growth: calculated by taking the sum of the Total length of potable mains, km table per year for the total size of the network nationally. Then, calculated the difference between each year to see total national network growth for each period (this is why the first figure is 2012-13).
- Renewed: totaled the length of potable mains renewed (excludes relining), km table for all companies, per year.
- From the data provided, I assume the renewals refer to replacing existing mains, not adding to total length of the network. The change in network length from the Total length of potable mains, km table, shows new mains that were added to grow the network size 

#### **Chart 5: 9 of 14 companies reduced their percentage of overdue tank inspections**

Summary: *Compare asset health between 2024 and 2025 (DWI)*

##### Sources
1. [Asset health & service reservoir integrity, England 2024](https://www.dwi.gov.uk/what-we-do/annual-report/drinking-water-2024/drinking-water-2024-summary-of-the-chief-inspectors-report-for-drinking-water-in-england/asset-health-and-service-reservoir-integrity/) Drinking Water Inspectorate (DWI)
	1.  2024: Figure 13/Table 19 (covers both companies in England and Wales)
2. [Asset health & service reservoir integrity, England 2025](https://www.dwi.gov.uk/what-we-do/annual-report/drinking-water-2025/drinking-water-2025-summary-of-the-chief-inspectors-report-for-drinking-water-in-england/asset-health-and-service-reservoir-integrity/) Drinking Water Inspectorate (DWI)
3. [Asset health, Wales 2025](https://www.dwi.gov.uk/what-we-do/annual-report/drinking-water-2025/drinking-water-2025-summary-of-the-chief-inspectors-report-for-drinking-water-in-wales/asset-health/) Drinking Water Inspectorate (DWI)
	1. 2025: England and Wales summary reports, asset health pages on separate tables

##### Files: [DWI Data (Codebooks & CSVs)](https://github.com/sfeirs/sfeirs.github.io/tree/main/project_data/dwi)
- DWI Asset Health Data codebook: [dwi_asset_health_data.ipynb](https://github.com/sfeirs/sfeirs.github.io/blob/main/project_data/dwi/dwi_asset_health_data.ipynb)
- CSV: [dwi_tank_inspections_2024_2025.csv](https://github.com/sfeirs/sfeirs.github.io/blob/main/project_data/dwi/dwi_tank_inspections_2024_2025.csv)
- Chart: [dwi_tank_inspections_2024_25.json](https://github.com/sfeirs/sfeirs.github.io/blob/main/project_data/dwi/dwi_tank_inspections_2024_25.json) (Vega-Lite)

##### Notes
- Data was reported separately for England and Wales. Data was merged between the Asset health & service reservoir integrity tables for England and the Asset health tables for Wales.
	- Years joined by company code, keeping only companies in both 2024 and 2025 reports.
	- partial-company codes CAM and SST, and small company VWP, are excluded from this analysis
- Data was scraped from HTML tables in the report
- Water company codes are slightly different between DWI and Ofwat for some companies. Codes have been updated to match Ofwat for consistency. [DWI glossary](https://www.dwi.gov.uk/what-we-do/annual-report/drinking-water-2025/drinking-water-2025-summary-of-the-chief-inspectors-report-for-drinking-water-in-england/?googsrc=ai-uk) was used for reference (SVT → SVE, UUT → UUW, HDC → HDD, DWR → WSH, YKS → YKY)
- Percentages were recalculated from the counts for both years from the scraped HTML tables (overdue/total tanks). This was done so both years are calculated the same.
- Percentage change calculated in percentage points , shows the percentage point difference between 2024 and 2025
##### Checks
- The 2024 DWI, Asset health Summary Report states there are 233 overdue tanks total. The data in the table provided adds up to 223 overdue tanks. It is unclear whether this was a typo, or other data is included in the statement total value. For this analysis, the data in the table is used for the comparison.

#### **Chart 6: Structural failures caused most of the top 50 water quality events in 2025**

Summary: *Highlight the most common cause of events reported in Top 50 water quality events, 2025*
##### Sources
1. [Annex C – Compliance failures and events, England 2025](https://www.dwi.gov.uk/what-we-do/annual-report/drinking-water-2025/drinking-water-2025-summary-of-the-chief-inspectors-report-for-drinking-water-in-england/annex-c-compliance-failures-and-events/) Drinking Water Inspectorate (DWI)
##### Files: [DWI Data (Codebooks & CSVs)](https://github.com/sfeirs/sfeirs.github.io/tree/main/project_data/dwi)
- DWI Compliance Failures codebook: [dwi_compliance_failures.ipynb](https://github.com/sfeirs/sfeirs.github.io/blob/main/project_data/dwi/dwi_compliance_failures.ipynb)
- CSV: [dwi_compliance_failures_events.csv](https://github.com/sfeirs/sfeirs.github.io/blob/main/project_data/dwi/dwi_compliance_failures_events.csv)
- Chart: [dwi_compliance_failures_chart.json](https://github.com/sfeirs/sfeirs.github.io/blob/main/project_data/dwi/dwi_compliance_failures_chart.json) (Vega-Lite)
##### Notes
- To keep number of Top 50 events accurate, I did not remove 2 additional water company codes that represent smaller companies."ICW: Icosa Water" and "AWI: Advanced Water Infrastructure Networks" are included in this dataset


#### **Chart 7: Most planned reservoirs will not arrive until after 2035**

Summary: *Highlight future, long-term plans to secure water supply*
##### Sources
1. [Written question HL7419: Reservoirs: Construction](https://questions-statements.parliament.uk/written-questions/detail/2025-05-13/hl7419#) (Written Questions API)
##### Files: [Parliament Reservoirs Codebooks & CSVs (Github)](https://github.com/sfeirs/sfeirs.github.io/tree/main/project_data/parliament_reservoirs)
- Parliament Reservoirs API notebook: [parliament_reservoirs_api.ipynb](https://github.com/sfeirs/sfeirs.github.io/blob/main/project_data/parliament_reservoirs/parliament_reservoirs_api.ipynb)
- CSV: [planned_reservoirs_HL7419.csv](https://github.com/sfeirs/sfeirs.github.io/blob/main/project_data/parliament_reservoirs/planned_reservoirs_HL7419.csv)
- Chart: [planned_reservoir_timeline.json](https://github.com/sfeirs/sfeirs.github.io/blob/main/project_data/parliament_reservoirs/planned_reservoir_timeline.json)
##### Notes:
- The original title **South East Strategic Resource Option** was renamed to White Horse Reservoir(formerly SESRO) to account for its updated name: https://national-infrastructure-consenting.planninginspectorate.gov.uk/projects/WA010005 

