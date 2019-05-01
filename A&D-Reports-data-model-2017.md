## ReportTypeEnum
`Disclosure`|`Aggregate`|`Nationwide`

## MSA
`id`

`name`

`state`

`state_name`

### Example
```json
"msa": {
        "id": "11500", 
        "name": "Anniston-Oxford", 
        "state": "AL", 
        "state_name": "Alabama"
    }
```

## ApplicantIncome
`applicantincome`: `ApplicantIncomeEnum`

`borrowercharacteristics`: [`BorrowerCharacteristic`]

## ApplicantIncomEnum
`LessThan50PercentOfMSAMedian`|`Between50And79PercentOfMSAMedian`|`Between80And99PercentOfMSAMedian`|`Between100And119PercentOfMSAMedia`|`GreaterThan120PercentOfMSAMedian`

## BorrowerCharacteristic
`RaceBorrowerCharacteristic`|`EthnicityBorrowerCharacteristic`|`MinorityStatusBorrowerCharacteristic`

## RaceBorrowerCharacteristic
`characteristic`: "Race"

`races`: [`RaceCharacteristic`]

## EthnicityBorrowerCharacteristic
`characteristic`: "Ethnicity"

`ethnicities`: [`EthnicityCharacteristic`]

## MinorityStatusBorrowerCharacteristic
`characteristic`: "Minority Status"

`minoritystatus`: [`MinorityStatusCharacteristic`]

## CharacteristicEnum
`Race`|`Ethnicity`|`MinorityStatus`

## Characteristic
`RaceCharacteristic`|`EthnicityCharacteristic`|`MinorityStatusCharacteristic`

## RaceCharacteristic
`race`: `RaceEnum`

`dispositions`: [`Disposition`]

## EthnicityCharacteristic
`ethnicity`: `EthnicityEnum`

`dispositions`: [`Disposition`]

## MinorityStatusCharacteristic
`minoritystatus`: `MinorityStatusEnum`

`dispositions`: [`Disposition`]

## RaceEnum
`AmericanIndianOrAlaskaNative`|`Asian`|`BlackOrAfricanAmerican`|`HawaiianOrPacific`|`White`|`NotProvided`|`TwoOrMoreMinority`|`Joint`

## EthnicityEnum
`HispanicOrLatino`|`NotHispanicOrLatino`|`NotAvailable`|`Joint`

## MinorityStatusEnum
`WhiteNonHispanic`|`OtherIncludingHispanic`

## Disposition
`disposition`: `ActionTakenTypeEnum`

`count`

`value`

### Example
```json
{
  "disposition": "Applications Received", 
  "count": 0, 
  "value": 0
}
```


