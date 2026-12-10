# Query notification rule
**`GET` /notification-rule/<notificationRuleId\>?fields=...**

### Description
Query a notification rule.

### Path parameters
Param                | Description
---------------------|-------------
`notificationRuleId` | Notification rule Id.

### Query parameters
Param       | Default       | Description
------------|---------------|-------------
`fields`    | _all fields_  | Fields to return _(see [Fields](#fields) below for all available fields)_.

### Fields
Field                | Return type       | Description
---------------------|-------------------|-------------
`id`                 | integer           | Rule Id.
`description`        | string            | Rule description.
`kind`               | string            | Rule kind.
`user`               | integer/null      | Rule User Id.
`close`              | string            | One of `Disabled`, `Enabled` or `AutoCloseOnly`.
`severity`           | integer           | Rule severity.
`kinds`              | array(string)     | List of notification kinds.
`rejectKinds`        | boolean           | `true` if notification kinds list should be excluded.
`identifiers`        | array(integer)    | List of identifiers.
`rejectIdentifiers`  | boolean           | `true` if identifiers list should be excluded.
`muteInMaintenance`  | boolean           | .
`disabled`           | boolean           | .
`onOpen`             | integer/null      | On open Webhook Id.
`onClose`            | integer/null      | On close Webhook Id.
`enabledInContainer` | boolean           | .
`ownerId`            | integer           | Container Id where the rule is created.

### Return codes
Error code  | Reason
------------|--------
`200`       | Success.
`400`       | Unknown field or invalid query param.
`401`       | Invalid or missing token.
`403`       | Insufficient permissions _(required: `API`+`READ`)_.
`404`       | Notification rule not found.

### Example
Curl request:
```bash
curl \
    -X GET 'https://api.infrasonar.com/notification-rule/456?fields=id,kind,description,severity,ownerId' \
    -H 'Authorization: Bearer XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX'
```

Response:
```json
{
    "id": 456,
    "kind": "Email",
    "description": "A rule for some specific notifications.",
    "severity": 2,
    "ownerId": 123
}
```
