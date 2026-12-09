# Update rule
**`POST` /container/<containerId\>/rule/<ruleId\>**

### Description
Update a new rule.

### Path parameters
Param               | Description
--------------------|-------------
`containerId`       | Container Id.
`ruleId`            | Rule Id.

### Query parameters
_none_

### Body
Param                | Type              | Required  | Description
---------------------|-------------------|-----------|-------------
`severity`           | integer           | No        | Rule severity.
`description`        | string            | No        | Rule description.
`close`              | string            | No        | One of `Disabled`, `Enabled` or `AutoCloseOnly`. Defaults to `AutoCloseOnly`.
`label`              | integer/null      | No        | Label Id.
`excludeLabel`       | integer/null      | No        | Exclude Label Id.
`conditions`         | array(integer)    | No        | List of Condition Ids.
`rejectConditions`   | boolean           | No        | `true` if conditions list should be excluded.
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
    -X POST 'https://api.infrasonar.com/container/123/rule/456' \
    -H 'Authorization: Bearer XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX' \
    -H 'Content-Type: application/json' \
    --data-raw '{
    "severity" 4,
    "label": 42
}'
```
