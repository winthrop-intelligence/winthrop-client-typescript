
# Deal


## Properties

Name | Type
------------ | -------------
`id` | number
`schoolId` | number
`vendorId` | number
`vendorNames` | Array&lt;string&gt;
`vendors` | [Array&lt;ContactSearchCoachOptionsCoachesInner&gt;](ContactSearchCoachOptionsCoachesInner.md)
`startAt` | Date
`endAt` | Date
`startOn` | Date
`endOn` | Date
`signed` | Date
`createdAt` | Date
`updatedAt` | Date
`text` | string
`autorenew` | boolean
`dealTypeId` | number
`archived` | boolean
`verified` | boolean
`pending` | boolean
`rawContractId` | number
`rawContract` | [RawContractTerms](RawContractTerms.md)

## Example

```typescript
import type { Deal } from '@winthrop-intelligence/winthrop-client-typescript'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "schoolId": null,
  "vendorId": null,
  "vendorNames": null,
  "vendors": null,
  "startAt": 2019-01-01T00:00Z,
  "endAt": 2019-01-01T00:00Z,
  "startOn": Tue Jul 01 00:00:00 UTC 2025,
  "endOn": Tue Jul 01 00:00:00 UTC 2025,
  "signed": 2019-01-01T00:00Z,
  "createdAt": 2019-01-01T00:00Z,
  "updatedAt": 2019-01-01T00:00Z,
  "text": null,
  "autorenew": null,
  "dealTypeId": null,
  "archived": null,
  "verified": null,
  "pending": null,
  "rawContractId": null,
  "rawContract": null,
} satisfies Deal

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as Deal
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


