
# IncomeReportAttachedFile

The income report after POST /income_reports/{incomeReportId}/attach_file (WINAD-10844), as GET /income_reports/{incomeReportId} shows it plus the name of its status.

## Properties

Name | Type
------------ | -------------
`id` | number
`coachId` | number
`rawContractId` | number
`year` | number
`createdAt` | Date
`updatedAt` | Date
`notes` | string
`contractStatusId` | number
`outsideIncomeCents` | number
`reportedPeriod` | string
`contractStatus` | string

## Example

```typescript
import type { IncomeReportAttachedFile } from '@winthrop-intelligence/winthrop-client-typescript'

// TODO: Update the object below with actual values
const example = {
  "id": 1,
  "coachId": 2,
  "rawContractId": 3,
  "year": 2020,
  "createdAt": 2019-01-01T00:00Z,
  "updatedAt": 2019-01-01T00:00Z,
  "notes": This is a note,
  "contractStatusId": 5,
  "outsideIncomeCents": 5250000,
  "reportedPeriod": July 1, 2022 - June 30, 2023,
  "contractStatus": COMPLETE,
} satisfies IncomeReportAttachedFile

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as IncomeReportAttachedFile
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


