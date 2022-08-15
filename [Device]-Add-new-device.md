## Resource: `/device`

| Method | Action         | Header                             | Request       | Response       |
| ------ | -------------- | ---------------------------------- | ------------- | -------------- |
| POST   | add new device | ["Content-Type: application/json"] | [#](#request) | [#](#response) |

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
  "services": []
}
```

- `services` will always start as an empty array, since it's a new device that has been added

Keep in mind that:

- In the case of a sucessifully addition, an HTTP status code of `201` should be expected with the above response body
- In the case of an incorrect use of `type`, or trying to add duplicates (same `name` and `type` between devices), an HTTP status code of `400` should be expected, with a common Spring error message body template as a response
