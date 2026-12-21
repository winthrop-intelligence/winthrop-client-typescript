
# IncomeReportAttachFileConflict


## Properties

Name | Type
------------ | -------------
`code` | string
`errors` | { [key: string]: Array&lt;string&gt;; }

## Example

```typescript
import type { IncomeReportAttachFileConflict } from '@winthrop-intelligence/winthrop-client-typescript'

// TODO: Update the object below with actual values
const example = {
  "code": null,
  "errors": {"raw_contract_id":["the income report already has a document"]},
} satisfies IncomeReportAttachFileConflict

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as IncomeReportAttachFileConflict
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


