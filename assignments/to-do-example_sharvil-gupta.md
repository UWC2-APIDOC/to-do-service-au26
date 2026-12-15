---
layout: default
description: Retrieve and create users in the To-Do Service with curl or Postman.
topic_type: reference
---

# Retrieve and create users

**Author:** `Sharvil Gupta`

These examples show how to retrieve a user with `GET /users/{userId}` and
create a user with `POST /users`.

## Before you begin

Start the local To-Do Service with the sample data. The examples use
`http://localhost:3000` as the base URL and assume the sample data contains
a user with ID `1`. If your service uses a different host or port, replace
the base URL in each request.

Use either curl or Postman to try the examples. Each POST request creates a
new record in your local data.

## curl examples

### Retrieve a user

Run this command in a terminal to retrieve the user with ID `1`.
The `-i` option includes the response headers so you can see the HTTP status.

```bash
curl -i http://localhost:3000/users/1
```

The service returns `200 OK` and a JSON response body like this:

```json
{
  "lastName": "Smith",
  "firstName": "Ferdinand",
  "email": "f.smith@example.com",
  "id": 1
}
```

### Create a user

Send the user's first name, last name, and email address as JSON.

```bash
curl -i -X POST http://localhost:3000/users \
  -H 'Content-Type: application/json' \
  -d '{
    "firstName": "Jane",
    "lastName": "Doe",
    "email": "jane.doe@example.com"
  }'
```

The service returns `201 Created` and the new user record. The service
assigns the ID, so the value in your response may differ.

```json
{
  "firstName": "Jane",
  "lastName": "Doe",
  "email": "jane.doe@example.com",
  "id": 7
}
```

## Postman examples

### Retrieve a user in Postman

1. Create a new HTTP request and select **GET**.
1. Enter `http://localhost:3000/users/1` in the URL field.
1. Select **Send**.

Check the response pane for `200 OK` and the user record in the JSON body.

```json
{
  "lastName": "Smith",
  "firstName": "Ferdinand",
  "email": "f.smith@example.com",
  "id": 1
}
```

### Create a user in Postman

1. Create a new HTTP request and select **POST**.
1. Enter `http://localhost:3000/users` in the URL field.
1. Under **Body**, select **raw**, then select **JSON** as the format.
   Postman sets the `Content-Type` header to `application/json`.
1. Paste the following request body, then select **Send**.

   ```json
   {
     "firstName": "Jane",
     "lastName": "Doe",
     "email": "jane.doe@example.com"
   }
   ```

Check the response pane for `201 Created` and the new user record. Use the
returned `id` if you want to retrieve this user in a follow-up GET request.

```json
{
  "firstName": "Jane",
  "lastName": "Doe",
  "email": "jane.doe@example.com",
  "id": 9
}
```
