---
# markdownlint-disable
# vale off
layout: default
description: GET and POST examples for the Seafood Restaurant Inventory API using JSON Server.
topic_type: reference
# test:
#   test_apps:
#     - json-server@0.17.4
#   server_url: localhost:3000
#   local_database: /food-db.json
#   testable:
#     - GET example / 200
#     - POST example / 201
# vale on
# markdownlint-enable
---

<!-- vale off -->

# Assignment 5.4

<!-- vale Google.Acronyms = off -->

**Author:** Sharvil Gupta

The Seafood Restaurant Inventory API manages seafood products available at a
restaurant. Each item has an ID, name, price, source location, meat type,
quality, and use-by date. Use `GET` to retrieve items from `/seafood` and
`POST` to create them.

## Start the local API server

In the VS Code terminal, go to the directory that contains `food-db.json` and
run the following command.

```bash
npx json-server@0.17.4 --watch food-db.json --port 3000
```

Keep the terminal running while you test the API. JSON Server uses
`food-db.json` as the database and serves requests at `http://localhost:3000`.

## curl examples

These examples use curl to send requests to `/seafood` on your local JSON
Server instance. If a template uses `{server_url}` in
`http://{server_url}/seafood`, replace `{server_url}` with `localhost:3000`.

### Retrieve an item with curl

The `GET` request retrieves the seafood item with ID `1`. When the item
exists, the server returns `200 OK` with a JSON object.

#### GET request in curl

```bash
curl -i http://localhost:3000/seafood/1
```

#### GET response in curl

The expected status is `200 OK`. The response body contains the item.

```json
{
  "id": 1,
  "name": "Atlantic Salmon",
  "price": 24.99,
  "importedFrom": "Norway - Atlantic salmon farm",
  "meatType": "Fatty, firm, pink fillet",
  "quality": "Premium, fresh",
  "expirationDate": "2026-11-13"
}
```

### Create an item with curl

The `POST` request sends the Branzino item details in a JSON request body.
JSON Server creates the item and assigns it an ID.

#### POST request in curl

```bash
curl -i -X POST http://localhost:3000/seafood \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Branzino",
    "price": 28.5,
    "importedFrom": "Greece - Mediterranean fish farm",
    "meatType": "Mild, flaky, white fillet",
    "quality": "Premium, fresh",
    "expirationDate": "2026-11-13"
}'
```

#### POST response in curl

The expected status is `201 Created`. If the database still contains the
original 15 items with IDs `1` through `15`, the response is expected to
include ID `16`.

```json
{
  "name": "Branzino",
  "price": 28.5,
  "importedFrom": "Greece - Mediterranean fish farm",
  "meatType": "Mild, flaky, white fillet",
  "quality": "Premium, fresh",
  "expirationDate": "2026-11-13",
  "id": 16
}
```

### Postman examples

Enter the request URL and select the HTTP method in Postman. Use the same
local server you started for the curl examples.

#### Retrieve an item with Postman

This example retrieves the Atlantic Salmon item with ID `1`.

##### GET request in Postman

1. Select `GET`.
2. Enter `http://localhost:3000/seafood/1`.
3. Leave the request body empty and click **Send**.

##### GET response in Postman

The expected status is `200 OK`. In the response **Body** tab, select
**Pretty** and **JSON** to view the item.

```json
{
  "id": 1,
  "name": "Atlantic Salmon",
  "price": 24.99,
  "importedFrom": "Norway - Atlantic salmon farm",
  "meatType": "Fatty, firm, pink fillet",
  "quality": "Premium, fresh",
  "expirationDate": "2026-11-13"
}
```

#### Create an item with Postman

This example creates a Branzino item.

##### POST request in Postman

1. Select `POST`.
2. Enter `http://localhost:3000/seafood`.
3. Add the request header and body shown below.
4. Click **Send**.

###### POST request headers in Postman

In the **Headers** tab, set the following request header.

| Key | Value |
| -------------- | ------------------ |
| `Content-Type` | `application/json` |

The server generates response headers such as `Date`, `ETag`, and
`Content-Length`.

###### POST request body in Postman

In the request **Body** tab, select **raw**, choose **JSON**, and paste the
following object.

```json
{
  "name": "Branzino",
  "price": 28.5,
  "importedFrom": "Greece - Mediterranean fish farm",
  "meatType": "Mild, flaky, white fillet",
  "quality": "Premium, fresh",
  "expirationDate": "2026-11-13"
}
```

##### POST response in Postman

The expected status is `201 Created`. The following example assumes the
database still contains its original 15 items.

```json
{
  "name": "Branzino",
  "price": 28.5,
  "importedFrom": "Greece - Mediterranean fish farm",
  "meatType": "Mild, flaky, white fillet",
  "quality": "Premium, fresh",
  "expirationDate": "2026-11-13",
  "id": 16
}
```

Each `POST` creates a separate record. If you run the curl example first,
the Postman response typically contains a different ID. Both response examples
illustrate the expected results for the supplied database.

## Verify the new item

After a successful `POST`, retrieve the full seafood collection and look for
the new item.

```bash
curl http://localhost:3000/seafood
```

To retrieve only the new item, use the ID from the `POST` response. Replace
`16` in the following command if the server assigned a different ID.

```bash
curl http://localhost:3000/seafood/16
```

JSON Server saves the new record to `food-db.json`.
