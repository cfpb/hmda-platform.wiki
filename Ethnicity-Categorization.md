## Hispanic or Latino

IF
* Applicant Ethnicity = Hispanic or Latino (1)

AND
* Co-Applicant Ethnicity equals 1, 3, 4, or 5

THEN
* Categorize as Hispanic or Latino (1)

## Not Hispanic or Latino
IF
* Applicant Ethnicity = Not Hispanic or Latino (2)

AND
* Co-Applicant Ethnicity equals 2, 3, 4, or 5

THEN
* Categorize as Not Hispanic or Latino (2)

## Joint 

IF
* Applicant Ethnicity = Hispanic or Latino (1)

AND
* Co-Applicant Ethnicity = Not Hispanic or Latino (2)

THEN
* Categorize as Joint


IF
* Applicant Ethnicity = Not Hispanic or Latino (2)

AND
* Co-Applicant Ethnicity = Hispanic or Latino (1)

THEN
* Categorize as Joint

## Ethnicity Not Available
IF
* Applicant Ethnicity = (3) or (4)

THEN
* Categorize as Ethnicity not available


