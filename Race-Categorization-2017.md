## Minority Race

IF
* Applicant Race: 1 = American Indian or Alaska Native (1)

AND

* Applicant Race: 2, 3, 4, 5 are blank

AND

* Co-applicant Race: 1, 2, 3, 4, 5 does not equal White (5)

THEN

* Categorize as American Indian or Alaska Native (1)

This is also true for Applicant Race: 1 = 2, 3, or 4


IF

* Applicant Race: 1 = American Indian or Alaska Native (1)

AND

* Applicant Race: 2 is White (5)

AND

* Co-applicant Race: 1, 2, 3, 4, 5 does not equal White (5)

THEN
* Categorize as American Indian or Alaska Native (1)

This is also true for Applicant Race: 1 = 2, 3, or 4

## Two or more minorities

IF

* Applicant has more than one minority race (1, 2, 3, or 4 in more than 1 of the 5 race data fields)

AND

* Co-applicant Race: 1, 2, 3, 4, 5 does not equal White (5)

THEN

* Categorize as 2 or more minority races

## Race Not Available

IF

* Applicant Race: 1 = 6 or 7

THEN

* Categorize as Race not available

## White
IF

* Applicant Race: 1 = 5  

AND

* Applicant Race: 2, 3, 4, 5 are blank

AND

* Co-applicant Race: 1, 2, 3, 4, 5 = 5, 6, 7, or 8

THEN

* Categorize as White

## Joint

IF

* Applicant or Co-Applicant has one or more minority race (1, 2, 3, or 4)

AND

* Applicant Race: 1 or Co-applicant Race: 1 equals White (5) and all else are blank

THEN

* Categorize as Joint


