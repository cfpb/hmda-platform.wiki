
## Sex Not Available
IF
* Sex of Applicant or Borrower = (3) or (4)

THEN
* Categorize as Sex not available 

## Male

IF
* Applicant Sex = 1 (Male)

AND
* Co-Applicant Sex  does not equal 2 (Female) or 6 (Male and Female)

THEN
* Categorize as Male

## Female

IF
* Applicant Sex = 2 (Female)

AND
* Co-Applicant Sex does not equal 1 (Male) or 6 (Male and Female)

THEN
* Categorize as Female (2)

## Joint 

IF
* Applicant Sex = 1 (Male)

AND
* Co-Applicant Sex = 2 (Female) or 6 (Male and Female)

THEN
* Categorize as Joint

IF
* Applicant Sex = 2 (Female)

AND
* Co-Applicant Sex equals 1 (Male) or 6 (Male and Female)

THEN
* Categorize as Joint

IF
* Applicant Sex = 6 (Male and Female)

OR 
* Co-Applicant Sex equals 6 (Male and Female)

THEN
* Categorize as Joint

