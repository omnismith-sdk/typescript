
# WorkspaceViewFilterValue

A string for eq / neq / gt / gte / lt / lte / contains / not_contains; a non-empty list of strings for in / not_in; exactly `[lower, upper]` for between; null or omitted for is_empty / is_not_empty (or masked restricted fields).

## Properties

Name | Type
------------ | -------------

## Example

```typescript
import type { WorkspaceViewFilterValue } from '@omnismith-sdk/typescript'

// TODO: Update the object below with actual values
const example = {
} satisfies WorkspaceViewFilterValue

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as WorkspaceViewFilterValue
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


