## Resource: `/device/{id}`

| Method | Action        | Header                             |
| ------ | ------------- | ---------------------------------- |
| DELETE | remove device | ["Content-Type: application/json"] |

Keep in mind that:

- In the case of success, or even when trying to delete a non-existent device, an HTTP status code of `204` should be expected with an empty body
