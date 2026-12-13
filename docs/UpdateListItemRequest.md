
# UpdateListItemRequest

Payload for updating an existing list item.

## Properties

Name | Type
------------ | -------------
`value` | string
`sort_order` | number
`tone` | string

## Example

```typescript
import type { UpdateListItemRequest } from '@omnismith-sdk/typescript'

// TODO: Update the object below with actual values
const example = {
  "value": Blue,
  "sort_order": 1,
  "tone": warning,
} satisfies UpdateListItemRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UpdateListItemRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


