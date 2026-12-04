# Close alert
**`PUT` /alert/<alertKs\>/close**

### Description
Close an alert. An optional message can be provided. Success _(204)_ is also returned when the alert is already closed.


### Path parameters
Param               | Description
--------------------|-------------
`alertKs`           | Alert key string _(ks)_.

### Body
Param           | Type      | Required  | Description
----------------|-----------|-----------|-------------
`message`       | string    | No        | Optional message _(max 2000 characters, default empty)_.
`isSolution`    | boolean   | No        | Mark as a solution to the problem _(requires a message of at least 60 characters unless configured diffrently by the `infrasonar_alert_minimum_solution_length` container property, default `false`)_.
`userId`        | integer   | No        | Optional Id of the user closing the alert. If omitted or `null`, defaults to the authenticated user for user tokens, or the assigner remains unset for container tokens.

### Return codes
Error code  | Reason
------------|--------
`204`       | Success.
`400`       | Invalid body or alert key string.
`401`       | Invalid or missing token.
`403`       | Insufficient permissions _(required: `API`+`ALERT_CHANGE`)_.
`404`       | User _(userId)_ not found.

### Example
Curl request:
```bash
curl \
    -X PUT 'https://api.infrasonar.com/alert/xxx/close' \
    -H 'Authorization: Bearer XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX' \
    -H 'Content-Type: application/json' \
    --data-raw '{
    "message": "Closed using the API"
}'
```
