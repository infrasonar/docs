# Remove rule
**`DELETE` /rule/<ruleId\>**

### Description
Remove a rule.

### Path parameters
Param               | Description
--------------------|-------------
`ruleId`            | Rule Id.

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
`404`       | Rule not found.

### Example
Curl request:
```bash
curl \
    -X DELETE 'https://api.infrasonar.com/rule/456' \
    -H 'Authorization: Bearer XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX'
```
