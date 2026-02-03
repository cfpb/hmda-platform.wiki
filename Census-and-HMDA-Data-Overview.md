## HMDA Census/Demographic File Creation and Validation
- [`pyhmda` Census data parsing tool in the platform](https://github.com/cfpb/hmda-platform/blob/master/common/src/main/pyhmda/README.md) for 2024-present
- [Census data creation repository](https://github.com/cfpb/hmda-census), for 2019-2024 data creation and reference.
- [FFIEC Census Flat File extract](https://github.com/Kibrael/census_api/blob/master/ffiec_census_flat_file.ipynb), for 2018 and 2017 reference.

## OMB Geographic Delineations 

- [OMB Publications on MSA](https://www.census.gov/programs-surveys/metro-micro/about/omb-bulletins.html)

## Census Delineation Files
The files linked on the site below are the basis for the MSA/MD code to name mapping work. The MSA/MD code to name file is used by the Platform to generate the A&D reports UI. The .xls file that saves from this page has several rows that are deleted before loading it to platform. 
- [Census Publications on MSA](https://www.census.gov/geographies/reference-files/time-series/demo/metro-micro/delineation-files.html)

## FFIEC Census Flat File
- The [FFIEC Census Flat File](https://www.ffiec.gov/data/census/flat-files) is produced by annually the FRB on behalf of the FFIEC
*Note: the Census Flat File is indexed starting at 1*

## HMDA Ops Uses of Census Data
- [Aggregate](https://ffiec.cfpb.gov/data-publication/aggregate-reports/) and [Disclosure](https://ffiec.cfpb.gov/data-publication/disclosure-reports/) reports
- [MSA/MD to tract mapping](https://github.com/cfpb/hmda-platform/blob/master/common/src/main/pyhmda/README.md)
- [LAR publication with appended Census demographic data](https://ffiec.cfpb.gov/documentation/publications/loan-level-datasets/lar-data-fields#census-fields-produced-by-the-us-census-bureau-and-appended-to-public-hmda-data)


## Methodology Used to Map Census to LAR data
- [Census geographic hierarchy](https://www.census.gov/content/dam/Census/data/developers/geoareaconcepts.pdf)
- Census/OMB MSA/MD codes [are mapped](https://github.com/cfpb/hmda-platform/blob/master/common/src/main/pyhmda/README.md) to HMDA LAR fields using a map of concatenated County FIPS codes and Census Tract codes. 
- For cases where Census Tract is reported as `NA` in the HMDA LAR data, the match is done only on County FIPS code.
- For cases where neither County FIPS code nor Census Tract are reported, the LAR data are not mapped to Census data.

*Please note that both County FIPS and Census Tract are strings of numerals that can have left padded zeros.*