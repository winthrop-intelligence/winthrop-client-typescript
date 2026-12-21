
# RequestedItemNote


## Properties

Name | Type
------------ | -------------
`replacementVersion` | string
`id` | number
`requestedItemId` | number
`note` | string
`userId` | number
`createdAt` | Date
`updatedAt` | Date

## Example

```typescript
import type { RequestedItemNote } from '@winthrop-intelligence/winthrop-client-typescript'

// TODO: Update the object below with actual values
const example = {
  "replacementVersion": null,
  "id": 1,
  "requestedItemId": 2,
  "note": Received employment contract.,
  "userId": 3,
  "createdAt": 2019-01-01T00:00Z,
  "updatedAt": 2019-01-01T00:00Z,
} satisfies RequestedItemNote

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RequestedItemNote
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


