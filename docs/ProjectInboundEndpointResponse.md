
# ProjectInboundEndpointResponse

Project-level summary of an inbound webhook endpoint including template metadata and delivery health.

## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`template_id` | string
`template_name` | string
`template_slug` | string
`mode` | string
`preset` | string
`enabled` | boolean
`url` | string
`last_delivery` | [ProjectInboundEndpointResponseLastDelivery](ProjectInboundEndpointResponseLastDelivery.md)
`last_signature_failure_at` | Date

## Example

```typescript
import type { ProjectInboundEndpointResponse } from '@omnismith-sdk/typescript'

// TODO: Update the object below with actual values
const example = {
  "id": 0195a8f2-c3e4-7123-8000-000000000010,
  "name": Stripe Customers,
  "template_id": 0195a8f2-c3e4-7123-8000-000000000001,
  "template_name": Customer,
  "template_slug": customer,
  "mode": upsert,
  "preset": stripe,
  "enabled": true,
  "url": https://api.omnismith.io/inbound/0195a8f2-c3e4-7123-8000-000000000000/0195a8f2-c3e4-7123-8000-000000000010,
  "last_delivery": null,
  "last_signature_failure_at": null,
} satisfies ProjectInboundEndpointResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ProjectInboundEndpointResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


