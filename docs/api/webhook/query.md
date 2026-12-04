# Query webhook
**`GET` /container/<containerId\>/webhook/<webhookId\>?fields=...**

### Description
Query webhook details.

### Path parameters
Param               | Description
--------------------|-------------
`containerId`       | Container Id.
`webhookId`         | Webhook Id.

### Query parameters
Param               | Default           | Description
--------------------|-------------------|-------------
`fields`            | _all fields_      | Fields to return _(see [Fields](#fields) below for all available fields)_.

### Fields
Field               | Return type       | Description
--------------------|-------------------|-------------
`id`                | integer           | Webhook Id.
`name`              | string            | Webhook name.
`description`       | string            | Webhook description.
`scopes`            | array(string)     | List of scopes defining which rules can use this webhook. See [Scopes](#scopes) below for all available scopes.
`isCascading`       | boolean           | When `true` the webhook is available in child containers.
`ownerId`           | integer           | Container Id where the webhook is created.

### Scopes
Scope               | Description
--------------------|-------------
`AlertOpen`         | Webhook can be used by rules triggered when a new alert is opened.
`AlertClose`        | Webhook can be used by rules triggered when an alert is closed or resolved.
`NotificationOpen`  | Webhook can be used by rules triggered when a new notification is opened or dispatched.
`NotificationClose` | Webhook can be used by rules triggered when a notification is closed or dismissed.

### Return codes
Error code  | Reason
------------|--------
`200`       | Success.
`400`       | Unknown field.
`401`       | Invalid or missing token.
`403`       | Insufficient permissions _(required: `API`+`READ`)_.
`404`       | Webhook not found.

### Example
Curl request:
```bash
curl \
    -X GET 'https://api.infrasonar.com/container/123/webhook/456' \
    -H 'Authorization: Bearer XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX'
```

Response:
```json
{
    "id": 456,
    "name": "Slack alerts",
    "description": "Messages to alerting channel",
    "scopes": ["AlertOpen", "AlertClose"],
    "ownerId": 123
}
```
