
# WorkspaceViewFilter

One saved filter condition inside a workspace view filter group. The value shape follows the operator.

## Properties

Name | Type
------------ | -------------
`field` | string
`operator` | string
`value` | [WorkspaceViewFilterValue](WorkspaceViewFilterValue.md)
`is_active` | boolean

## Example

```typescript
import type { WorkspaceViewFilter } from '@omnismith-sdk/typescript'

// TODO: Update the object below with actual values
const example = {
  "field": platform,
  "operator": eq,
  "value": null,
  "is_active": true,
} satisfies WorkspaceViewFilter

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WorkspaceViewFilter
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


