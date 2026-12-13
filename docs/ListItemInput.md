
# ListItemInput

Specification for an individual list item option.

## Properties

Name | Type
------------ | -------------
`value` | string
`sort_order` | number
`id` | string
`tone` | string

## Example

```typescript
import type { ListItemInput } from '@omnismith-sdk/typescript'

// TODO: Update the object below with actual values
const example = {
  "value": Red,
  "sort_order": 0,
  "id": 019a6b2c-8c3a-7c2e-8b3f-6c8a1a2b3c4d,
  "tone": danger,
} satisfies ListItemInput

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ListItemInput
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


