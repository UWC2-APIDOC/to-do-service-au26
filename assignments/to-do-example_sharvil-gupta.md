---
layout: default
description: Retrieve a user by ID or create a user in the To-Do Service API.
topic_type: reference
# test:
#   test_apps:
#     - json-server@0.17.4
#   server_url: localhost:3000
#   local_database: /api/to-do-db-source.json
#   testable:
#     - GET example / 200
#     - POST example / 201
---

# Retrieve and create users

<!-- vale Google.Acronyms = off -->

**Author:** Sharvil Gupta

Use `GET /users/1` to retrieve the user with ID `1`. Use `POST /users` to
create a user with a first name, a last name, and an email address.

These examples use `http://localhost:3000` as the base URL. Start the local
To-Do Service API before sending requests. If your server runs at a different
address, replace the base URL in each example with your server's base URL.

## curl examples

Run these commands in a terminal to retrieve an existing user and create a new
one.

### `GET` example (curl)

This request retrieves the user with ID `1`.

#### `GET` example request (curl)

```bash
curl http://localhost:3000/users/1
```

#### `GET` example response (curl)

The server returns `200 OK` and a JSON object containing the user record.

```json
{
  "lastName": "Smith",
  "firstName": "Ferdinand",
  "email": "f.smith@example.com",
  "id": 1
}
```

### `POST` example (curl)

This request creates a user named Jane Doe.

#### `POST` example request (curl)

```bash
curl -X POST http://localhost:3000/users \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "Jane",
    "lastName": "Doe",
    "email": "jane.doe@example.com"
  }'
```

#### `POST` example response (curl)

The server returns `201 Created` and the new user record. The server assigns
the ID, so the value in your response can differ from the example.

```json
{
  "firstName": "Jane",
  "lastName": "Doe",
  "email": "jane.doe@example.com",
  "id": 7
}
```

## Postman examples

Use Postman to send the requests and inspect the status code and JSON response.

### `GET` example (Postman)

#### `GET` example request (Postman)

1. Create an HTTP request and select `GET`.
2. Enter `http://localhost:3000/users/1` in the URL field.
3. Select **Send**.

#### `GET` example response (Postman)

Postman displays `200 OK` and the user record in the response body.

```json
{
  "lastName": "Smith",
  "firstName": "Ferdinand",
  "email": "f.smith@example.com",
  "id": 1
}
```

### `POST` example (Postman)

#### `POST` example request (Postman)

1. Create an HTTP request and select `POST`.
2. Enter `http://localhost:3000/users` in the URL field.
3. In **Body**, select **raw**, then select **JSON** as the format.
4. Paste the request body below and select **Send**.

##### `POST` request headers (Postman)

Selecting **JSON** for the raw body sets the request's content type.

```http
Content-Type: application/json
```

##### `POST` request body (Postman)

```json
{
  "firstName": "Jane",
  "lastName": "Doe",
  "email": "jane.doe@example.com"
}
```

#### `POST` example response (Postman)

Postman displays `201 Created` and the new user record, including the
server-assigned ID.

```json
{
  "firstName": "Jane",
  "lastName": "Doe",
  "email": "jane.doe@example.com",
  "id": 9
}
```
