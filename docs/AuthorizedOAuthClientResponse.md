
# AuthorizedOAuthClientResponse

Summary of an external OAuth/MCP client currently authorized by the authenticated user.

## Properties

Name | Type
------------ | -------------
`client_id` | string
`client_name` | string
`scopes` | Array&lt;string&gt;
`project_ids` | Array&lt;string&gt;
`authorized_at` | Date
`last_used_at` | Date

## Example

```typescript
import type { AuthorizedOAuthClientResponse } from '@omnismith-sdk/typescript'

// TODO: Update the object below with actual values
const example = {
  "client_id": omni_client_0195a8f2c3e471238000000000000001,
  "client_name": Claude Desktop,
  "scopes": ["mcp:read","mcp:write"],
  "project_ids": ["0190a1b2-c3d4-7e8f-9a0b-1c2d3e4f5a6b"],
  "authorized_at": 2026-08-26T12:00Z,
  "last_used_at": 2026-08-26T12:30Z,
} satisfies AuthorizedOAuthClientResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AuthorizedOAuthClientResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


