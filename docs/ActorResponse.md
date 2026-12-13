
# ActorResponse

Structured attribution identifying the principal that initiated a write or event

## Properties

Name | Type
------------ | -------------
`kind` | string
`id` | string
`name` | string

## Example

```typescript
import type { ActorResponse } from '@omnismith-sdk/typescript'

// TODO: Update the object below with actual values
const example = {
  "kind": user,
  "id": 018b2f1b-8c1a-75b3-8000-7f0000010000,
  "name": demo@omnismith.io,
} satisfies ActorResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ActorResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


