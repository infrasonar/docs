# Create notification rule
**`POST` /container/<containerId\>/notification-rule**

### Description
Create a new notification rule.

### Path parameters
Param               | Description
--------------------|-------------
`containerId`       | Container Id.

### Query parameters
_none_

### Body
Param                | Type              | Required  | Description
---------------------|-------------------|-----------|-------------
`kind`               | string            | Yes       | Notification rule kind.
`severity`           | integer           | Yes       | Notification rule severity.
`description`        | string            | No        | Notification rule description.
`close`              | string            | No        | One of `Disabled`, `Enabled` or `AutoCloseOnly`. Defaults to `AutoCloseOnly`.
`kinds`              | array(string)     | No        | List of notification kinds.
`rejectKinds`        | boolean           | No        | `true` if notification kinds list should be excluded. Defaults to `true`.
`identifiers`        | array(integer)    | No        | List of identifier Ids.
`rejectIdentifiers`  | boolean           | No        | `true` if identifiers list should be excluded. Defaults to `true`.
`onOpen`             | integer/null      | No        | On open Webhook Id. Only applicable when kind is `Webhook`.
`onClose`            | integer/null      | No        | On close Webhook Id. Only applicable when kind is `Webhook`.
`userId`             | integer/null      | Depends   | Rule User Id. Only applicable when kind is `App`, `Email`, `SMS`, `VoiceCall` or `WhatsApp`.

### Return codes
Error code  | Reason
------------|--------
`201`       | Success.
`400`       | Invalid body.
`401`       | Invalid or missing token.
`403`       | Insufficient permissions _(required: `API`+`RULE_MANAGEMENT`)_.
`404`       | Container not found.

### Example
Curl request:
```bash
curl \
    -X POST 'https://api.infrasonar.com/container/123/notification-rule' \
    -H 'Authorization: Bearer XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX' \
    -H 'Content-Type: application/json' \
    --data-raw '{
    "kind": "Email",
    "severity" 1,
    "identifiers": [
        41,
        42
    ],
    "rejectIdentifiers": false
}'
```

Response:
```json
{
    "notificationRuleId": 456
}
```
