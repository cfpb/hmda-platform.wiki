## HMDA Census/Demographic File Creation and Validation
- [`pyhmda` Census data parsing tool in the platform](https://github.com/cfpb/hmda-platform/blob/master/common/src/main/pyhmda/README.md) for 2024-present
- [Census data creation repository](https://github.com/cfpb/hmda-census), for 2019-2024 data creation and reference.
- [FFIEC Census Flat File extract](https://github.com/Kibrael/census_api/blob/master/ffiec_census_flat_file.ipynb), for 2018 and 2017 reference.-
- [Census Output File Cuts for HMDA](https://github.com/cfpb/hmda-census/tree/master/output)

## HMDA Platform Census Data
- [Base resource folder](https://raw.githubusercontent.com/cfpb/hmda-platform/v2.10.5/common/src/main/resources/)
- [Raw v2 2018 MSA data](https://raw.githubusercontent.com/cfpb/hmda-platform/v2.10.5/common/src/main/resources/census_2018_MSAMD_name.txt)

## OMB Geographic Delineations 

- [OMB Publications on MSA](https://www.census.gov/programs-surveys/metro-micro/about/omb-bulletins.html)

## Census Delineation Files
The files linked on the site below are the basis for the MSA/MD code to name mapping work. The MSA/MD code to name file is used by the Platform to generate the A&D reports UI. The .xls file that saves from this page has several rows that are deleted before loading it to platform. 
[Temp PR link for use of data file](https://github.com/cfpb/HMDA_Data_Science_Kit/pull/84/files#diff-fe83f6f0e724c27eae148d7e506b2b49R65)
- [Census Publications on MSA](https://www.census.gov/geographies/reference-files/time-series/demo/metro-micro/delineation-files.html)

## FFIEC Census Flat File
- The [FFIEC Census Flat File](https://www.ffiec.gov/censusapp.htm) is produced by annually the FRB on behalf of the FFIEC
*Note: the Census Flat File is indexed starting at 1*

## Census MSA Name to Code Mapping
- [MSA to name mapping](https://www.census.gov/population/estimates/metro-city/0312msa.txt) is a data file showing name to code mappings for MSA level data.

## HMDA Ops Uses of Census Data
- Aggregate and Disclosure reports
- MSA/MD to tract mapping
- LAR publication with appended Census demographic data

## HMDA Data Science Census Tools

## Census Fields and Derived or Calculated Fields used in A&D Reports

- Median Income Percentage: Calculated percent of applicant income to FFIEC MSA/MD median family income
- Applicant Income as a Percentage of Median Family Income: Bucketized calculation of applicant income and FFIEC MSA/MD median family income
- Median house age (tract): Field 953 in the FFIEC Census file, mapped from 11 digit Census tract
- Median age calculated: 
- MSA-MD: Field 2 in the FFIEC Census file, mapped from 11 digit Census tract
- MSA-MD-Name: From the Census delineation file, mapped from MSA/MD code


## Census Fields Appended to public LAR data
*These fields are taken from the FFIEC Census Flat File or the Census Delineation Files*

- MSA-MD: Field 2 in the FFIEC Census file, mapped from 11 digit Census tract
- Total Persons (tract): Field 15 of the FFIEC Census file, mapped from 11 digit Census tract
- Minority population percent: Field 21 of the FFIEC Census file, mapped from 11 digit Census tract
- FFIEC MSA/MD Median Family Income: Field 14 of the FFIEC Census File, mapped from 11 digit Census tract
- Percent of Median MSA Income (tract): Field 13 in the FFIEC Census File, mapped from 11 digit Census tract
- Total Owner Occupied Housing Units: Field 916 of the FFIEC Census Flat File, mapped from 11 digit Census tract
- Total 1-4 Family Housing Units: Field 900 of the FFIEC Census Flat File, mapped from 11 digit Census 

- Median family income tract level: Field 580 of FFIEC Census file, mapped from 11 digit Census tract
tract (not published but used in calculation of tract to MSA median family income percent)
- Median house age (tract): Field 953 in the FFIEC Census file, mapped from 11 digit Census tract


## Methodology Used to Map Census to LAR data
- [Census geographic hierarchy](https://www.census.gov/content/dam/Census/data/developers/geoareaconcepts.pdf)
- Census/OMB MSA/MD codes are mapped to to HMDA LAR fields using a map of concatenated County FIPS codes and Census Tract codes. 

- For cases where Census Tract is reported as `NA` in the HMDA LAR data, the match is done only on County FIPS code.

- For cases where neither County FIPS code nor Census Tract are reported, the LAR data are not mapped to Census data.

*Please note that both County FIPS and Census Tract are strings of numerals that can have left padded zeros.*