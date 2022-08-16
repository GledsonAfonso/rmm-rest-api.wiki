## Resource: `/device/{id}`

| Method | Action           | Header                             | Response       |
| ------ | ---------------- | ---------------------------------- | -------------- |
| GET    | get device by id | ["Content-Type: application/json"] | [#](#response) |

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

- In the case of a success, an HTTP status code of `200` should be expected with the above response body
- In the case there's no device to return, an HTTP status code of `404` should be expected, with an empty body as a response
