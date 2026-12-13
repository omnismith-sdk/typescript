
# ListOptionOverviewResponse

Selectable choice option for a list attribute.

## Properties

Name | Type
------------ | -------------
`id` | string
`value` | string
`tone` | string

## Example

```typescript
import type { ListOptionOverviewResponse } from '@omnismith-sdk/typescript'

// TODO: Update the object below with actual values
const example = {
  "id": 019a6b2c-8c3a-7c2e-8b3f-6c8a1a2b3c4d,
  "value": Active,
  "tone": neutral,
} satisfies ListOptionOverviewResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ListOptionOverviewResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


