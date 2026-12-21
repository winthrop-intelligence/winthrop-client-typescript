
# PendingGameContractState


## Properties

Name | Type
------------ | -------------
`rawContractId` | number
`schoolId` | number
`gameIntakeState` | string
`pending` | boolean
`receipt` | [PendingGameContractStateReceipt](PendingGameContractStateReceipt.md)

## Example

```typescript
import type { PendingGameContractState } from '@winthrop-intelligence/winthrop-client-typescript'

// TODO: Update the object below with actual values
const example = {
  "rawContractId": null,
  "schoolId": null,
  "gameIntakeState": null,
  "pending": null,
  "receipt": null,
} satisfies PendingGameContractState

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PendingGameContractState
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


