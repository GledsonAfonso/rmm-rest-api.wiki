## Resource: `/device`

| Method | Action          | Header                             | Response       |
| ------ | --------------- | ---------------------------------- | -------------- |
| GET    | get all devices | ["Content-Type: application/json"] | [#](#response) |

#

### Response

```json
[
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
]
```

Keep in mind that:

- In the case of success, an HTTP status code of `200` should be expected with the above response body
- In the case there's no device to return, an HTTP status code of `404` should be expected, with an empty body as a response