
# TemplateOverviewResponse

Template schema definition with bound attributes, validation rules, executable actions, and the inbound endpoints that feed it.

## Properties

Name | Type
------------ | -------------
`id` | string
`slug` | string
`name` | string
`description` | string
`display_attribute_id` | string
`display_attribute_slug` | string
`attributes` | [Array&lt;TemplateAttributeOverviewResponse&gt;](TemplateAttributeOverviewResponse.md)
`rules` | [Array&lt;EntityRuleOverviewResponse&gt;](EntityRuleOverviewResponse.md)
`actions` | [Array&lt;EntityActionOverviewResponse&gt;](EntityActionOverviewResponse.md)
`inbound_endpoints` | [Array&lt;InboundEndpointOverviewResponse&gt;](InboundEndpointOverviewResponse.md)

## Example

```typescript
import type { TemplateOverviewResponse } from '@omnismith-sdk/typescript'

// TODO: Update the object below with actual values
const example = {
  "id": 018b2f1b-8c1a-75b3-8000-7f0000010010,
  "slug": dev_ticket,
  "name": Dev Ticket,
  "description": Engineering issue or task,
  "display_attribute_id": 018b2f1b-8c1a-75b3-8000-7f0000010000,
  "display_attribute_slug": title,
  "attributes": null,
  "rules": null,
  "actions": null,
  "inbound_endpoints": null,
} satisfies TemplateOverviewResponse

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as TemplateOverviewResponse
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


