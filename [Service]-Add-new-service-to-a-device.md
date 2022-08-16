## Resource: `/service`

| Method | Action                      | Header                             | Request       | Response       |
| ------ | --------------------------- | ---------------------------------- | ------------- | -------------- |
| POST   | add new service to a device | ["Content-Type: application/json"] | [#](#request) | [#](#response) |

#

### Request

```json
{
  "type": "string",
  "device": 1234
}
```

- `type` can be any of the following: `antivirus`, `backup`, `psa`, or `screen-share`
- `device` should be the id of an existing device

#

### Response

```json
{
  "id": 1234,
  "type": "string"
}
```

- `id` is the service's id

Keep in mind that:

- In the case of success, an HTTP status code of `201` should be expected with the above response body
- In the case of incorrect use of `type`, an HTTP status code of `400` should be expected, with a common Spring error message body as a response
- In the case of trying to add duplicates, an HTTP status code of `400` should be expected, with an empty body as a response
- In the case of trying to add a service to a non-existent device, an HTTP status code of `404` should be expected, with an empty body as a response
