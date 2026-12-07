# Create rule
**`POST` /container/<containerId\>/rule**

### Description
Create a new rule.

### Path parameters
Param               | Description
--------------------|-------------
`containerId`       | Container Id.

### Query parameters
_none_

### Body
Param                | Type              | Required  | Description
---------------------|-------------------|-----------|-------------
`kind`               | string            | Yes       | Rule kind.
`severity`           | integer           | Yes       | Rule severity.
`description`        | string            | No        | Rule description.
`close`              | string            | No        | One of `Disabled`, `Enabled` or `AutoCloseOnly`. Defaults to `AutoCloseOnly`.
`label`              | integer/null      | No        | Label Id.
`excludeLabel`       | integer/null      | No        | Exclude Label Id.
`conditions`         | array(integer)    | No        | List of Condition Ids.
`rejectConditions`   | boolean           | No        | `true` if conditions list should be excluded.
`onOpen`             | integer/null      | No        | On open Webhook Id.
`onClose`            | integer/null      | No        | On close Webhook Id.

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
    -X POST 'https://api.infrasonar.com/container/123/rule' \
    -H 'Authorization: Bearer XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX' \
    -H 'Content-Type: application/json' \
    --data-raw '{
    "kind": "Email",
    "severity" 4,
    "label": 42
}'
```

Response:
```json
{
    "ruleId": 456
}
```
