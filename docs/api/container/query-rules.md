# Query container rules
**`GET` /container/<containerId\>/rules?fields=...**

### Description
Query all rules for a given container. Containers inherit parent rules, so those are included too.

### Path parameters
Param               | Description
--------------------|-------------
`containerId`       | Container Id.

### Query parameters
Param       | Default       | Description
------------|---------------|-------------
`fields`    | `id`          | Fields to return _(see [Fields](#fields) below for all available fields)_.

### Fields
Field                | Return type       | Description
---------------------|-------------------|-------------
`id`                 | integer           | Rule Id.
`description`        | string            | Rule description.
`kind`               | string            | Rule kind.
`user`               | integer/null      | .
`close`              | number            | .
`severity`           | integer           | .
`label`              | integer/null      | .
`excludeLabel`       | integer/null      | .
`conditions`         | array(integer)    | .
`rejectConditions`   | boolean           | .
`disabled`           | boolean           | .
`onOpen`             | integer/null      | .
`onClose`            | integer/null      | .
`enabledInContainer` | boolean           | .
`ownerId`            | integer           | Container Id where the rule is created.

### Return codes
Error code  | Reason
------------|--------
`200`       | Success.
`400`       | Unknown field or invalid query param.
`401`       | Invalid or missing token.
`403`       | Insufficient permissions _(required: `API`+`READ`)_.
`404`       | Container not found.

### Example
Curl request:
```bash
curl \
    -X GET 'https://api.infrasonar.com/container/123/rules?fields=id,description,severity,ownerId' \
    -H 'Authorization: Bearer XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX'
```

Response:
```json
[
    {
        "id": 456,
        "description": "A rule for some specific alerts.",
        "severity": 2,
        "ownerId": 123
    }
]
```
