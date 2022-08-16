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

- It is not possible to alter the `services` property through this endpoint. If there's any need to do that, please refer to the [services section][services-section]
- In the case of success, an HTTP status code of `202` should be expected with the above response body
- In the case of incorrect use of `type`, an HTTP status code of `400` should be expected, with a common Spring error message body template as a response

<!-- External links -->
[services-section]: https://github.com/GledsonAfonso/rmm-rest-api/wiki/Service