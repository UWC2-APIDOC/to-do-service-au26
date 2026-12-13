---
# markdownlint-disable
# vale off
layout: default
nav_order: 7
parent: Tutorials
description: Find a task by user ID, update its description and warning, and verify the changes.
topic_type: tutorial
tags:
    - api
categories:
    - tutorial
prerequisites:
    - /before-you-start-a-tutorial
related_pages:
    - /api/task
    - /tutorials/add-a-new-task
api_endpoints:
    - GET /tasks
    - PATCH /tasks/{taskId}
version: "v1.0"
last_updated: "2026-12-13"
# vale on
# markdownlint-enable
---

# Tutorial: Update a task

Use `PATCH /tasks/{taskId}` to add milk to a shopping list and change its
warning to five minutes. The request updates the task's `description` and
`warning` fields. Fields you omit keep their values.

## Before you start

Complete [Before you start a tutorial](../before-you-start-a-tutorial.md)
and leave the local service running at `http://localhost:3000`. Run these
commands in Bash. On Windows, use Git Bash. Use the sample data
because this tutorial writes changes to your local database file.

## Find the task ID

1. List tasks that belong to user `1`.

   ```shell
   curl --include 'http://localhost:3000/tasks?userId=1'
   ```

1. Check for `200 OK`. The response body is an array of tasks. This excerpt
   shows the fields you need to identify the sample task and verify the update.

   ```json
   [
     {
       "userId": 1,
       "title": "Grocery shopping",
       "dueDate": "2025-09-20T17:00",
       "id": 1
     }
   ]
   ```

1. Find the task titled `Grocery shopping` and note its `id`, title,
   and due date. In the sample data, the task's `id` is `1`.

The `userId` query parameter filters the task collection. The task's
`id` goes in the URL path for the update. For more filter examples, see
[JSON Server filters](https://github.com/typicode/json-server/tree/v0.17.4#filter).

## Update the task

1. Send the request. If your task has a different ID, replace `1` in
   `/tasks/1` with that ID. Put the fields you want to change in the JSON
   body. Send `warning` as a string, as shown.

   ```shell
   curl --include --request PATCH 'http://localhost:3000/tasks/1' \
     --header 'Content-Type: application/json' \
     --data '{"description":"eggs, bacon, gummy bears, milk","warning":"5"}'
   ```

1. Check for `200 OK`. The response contains the full updated task. With
   the sample data, the response body looks like this.

   ```json
   {
     "userId": 1,
     "title": "Grocery shopping",
     "description": "eggs, bacon, gummy bears, milk",
     "dueDate": "2025-09-20T17:00",
     "warning": "5",
     "id": 1
   }
   ```

   If you get `404 Not Found`, check that the ID in the URL matches a
   task's `id` from the filtered list.

## Verify the changes

In the PATCH response, confirm that `description` includes milk and
`warning` is the string `"5"`. Compare `title` and `dueDate` with the
values you noted from the filtered list to confirm they stayed the same.
