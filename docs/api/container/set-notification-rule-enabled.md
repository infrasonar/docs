# Enabled/disable notification rule
**`PATCH` /container/<containerId\>/notification-rule/<notificationRuleId\>**

### Description
Enable/disable a notification rule for the container.

### Path parameters
Param                | Description
---------------------|-------------
`containerId`        | Container Id.
`notificationRuleId` | Notification rule Id.

### Query parameters
_none_

### Body
Param       | Type      | Required  | Description
------------|-----------|-----------|-------------
`enabled`   | boolean   | Yes       | When `true`, the rule is enabled on this container.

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
    -X PATCH 'https://api.infrasonar.com/container/123/notification-rule/456' \
    -H 'Authorization: Bearer XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX' \
    -H 'Content-Type: application/json' \
    --data-raw '{
    "enabled" true
}'
```
