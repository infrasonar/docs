# Update notification rule
**`POST` /container/<containerId\>/notification-rule/<notificationRuleId\>**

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
`severity`           | integer           | No        | Notification rule severity.
`description`        | string            | No        | Notification rule description.
`close`              | string            | No        | One of `Disabled`, `Enabled` or `AutoCloseOnly`. Defaults to `AutoCloseOnly`.
`kinds`              | array(string)     | No        | List of notification kinds.
`rejectKinds`        | boolean           | No        | `true` if notification kinds list should be excluded.
`identifiers`        | array(integer)    | No        | List of identifier Ids.
`rejectIdentifiers`  | boolean           | No        | `true` if identifiers list should be excluded.
`onOpen`             | integer/null      | No        | On open Webhook Id. Only applicable when kind is `Webhook`.
`onClose`            | integer/null      | No        | On close Webhook Id. Only applicable when kind is `Webhook`.

### Return codes
Error code  | Reason
------------|--------
`204`       | Success.
`400`       | Invalid body.
`401`       | Invalid or missing token.
`403`       | Insufficient permissions _(required: `API`+`RULE_MANAGEMENT`)_.
`404`       | Container not found.

### Example
Curl request:
```bash
curl \
    -X POST 'https://api.infrasonar.com/container/123/notification-rule/456' \
    -H 'Authorization: Bearer XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX' \
    -H 'Content-Type: application/json' \
    --data-raw '{
    "severity" 1,
    "identifiers": [
        41,
        42
    ],
    "rejectIdentifiers": false
}'
```
