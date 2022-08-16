## Resource: `/device/{id}`

| Method | Action        | Header                             | Request       | Response       |
| ------ | ------------- | ---------------------------------- | ------------- | -------------- |
| PUT    | update device | ["Content-Type: application/json"] | [#](#request) | [#](#response) |

#

### Request

```json
{
  "name": "string",
  "type": "string"
}
```

- `type` can be either `windows` or `mac`

#

### Response

```json
{
  "id": 1234,
  "name": "string",
  "type": "string",
  "services": [
    {
      "id": 1234,
      "type": "string"
    }
  ]
}
```

Keep in mind that:

- In the case of success, an HTTP status code of `202` should be expected with the above response body
- In the case of incorrect use of `type`, an HTTP status code of `400` should be expected, with a common Spring error message body template as a response
