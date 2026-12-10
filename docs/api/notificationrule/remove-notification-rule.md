# Remove notification rule
**`DELETE` /notification-rule/<notificationRuleId\>**

### Description
Remove a notification rule.

### Path parameters
Param                | Description
---------------------|-------------
`notificationRuleId` | Notification rule Id.

### Query parameters
_none_

### Body
_none_

### Return codes
Error code  | Reason
------------|--------
`204`       | Success.
`401`       | Invalid or missing token.
`403`       | Insufficient permissions _(required: `API`+`RULE_MANAGEMENT`)_.
`404`       | Notification rule not found.

### Example
Curl request:
```bash
curl \
    -X DELETE 'https://api.infrasonar.com/notification-rule/456' \
    -H 'Authorization: Bearer XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX'
```
