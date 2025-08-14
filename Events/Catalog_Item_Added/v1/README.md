# CatalogItemAddedEvent

This event is published whenever a new item is created in the Catalog service.  
Its purpose is to notify other services (e.g., search, analytics, recommendation) about the new item.

## Version
`1`

## Event Type
`CatalogItemAdded`

## Message Structure (JSON Schema)
[CatalogItemAdded.schema.json](./CatalogItemAdded.schema.json)

## Fields

| Field               | Type      | Required | Description |
|--------------------|-----------|----------|-------------|
| **version**        | integer   | ✅        | The message version. For this version, the value is always `1`. |
| **eventType**      | string    | ✅        | The type of the event. Always `CatalogItemAdded`. |
| **timestamp**      | string    | ✅        | The event creation time in ISO8601 format (UTC). |
| **data.name**      | string    | ✅        | The item name. |
| **data.description**| string   | ❌        | The item description. |
| **data.category**  | string    | ✅        | The catalog category of the item. |
| **data.brand**     | string    | ✅        | The item brand. |
| **data.slug**      | string    | ✅        | The item slug (lowercase letters, numbers, and `-` only). |
| **data.detailUrl** | string    | ✅        | The URL to the item details (must be a valid URI). |
