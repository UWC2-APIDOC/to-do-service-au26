---
# markdownlint-disable
# vale off
layout: default
nav_order: 6
parent: To-Do Service API
#
description: Learn what the To-Do Service API does, run it locally, and try your first request.
topic_type: overview
tags:
    - introduction
categories:
    - tutorial
ai_relevance: high
importance: 9
prerequisites: []
related_pages:
    - /before-you-start-a-tutorial
    - /tutorials/add-a-new-task
    - /tutorials/enroll-a-new-user
    - /api/get-tasks-by-user-api-reference
examples:
    - GET /tasks?userId=1
api_endpoints:
    - GET /tasks?userId={id}
    - POST /users
    - POST /tasks
version: "v1.0"
last_updated: "2026-12-10"
# vale on
# markdownlint-enable
---

# To-Do Service API `Shar Gupta`

<!-- vale off -->

The To-Do Service API is a mock REST API for practicing how to manage
users and their to-do lists. Run it locally with JSON Server and use
the sample data to try requests.

The API has two main resources.

- **Users (`/users`)** represent people who can be assigned tasks.
- **Tasks (`/tasks`)** store to-do items, including a title, a due date,
  and a reminder lead time. Each task's `userId` identifies the user
  assigned to it.

## Quickstart

1. Follow [Before you start a tutorial](before-you-start-a-tutorial.md)
   to start the API on your computer.
2. In a separate terminal, run the following command to list the tasks
   assigned to sample user `1`.

   ```bash
   curl -i 'http://localhost:3000/tasks?userId=1'
   ```

3. Look for the `200 OK` status and a JSON array. With the sample data,
   the array contains two tasks, each with `"userId": 1`.

To make your first write request, follow
[Add a new task](tutorials/add-a-new-task.md).

## Tutorials

| I want to | Tutorial |
| --- | --- |
| Create a user with `POST /users` | [Enroll a new user](tutorials/enroll-a-new-user.md) |
| Create a task with `POST /tasks` | [Add a new task](tutorials/add-a-new-task.md) |

## API reference

Use the reference to look up resource fields and request details.
When a reference uses `{base_url}`, replace it with
`http://localhost:3000` for the default local setup.

- [User resource](api/user.md) describes user fields and links to
  operations for retrieving users.
- [Task resource](api/task.md) describes task fields, including
  `userId`, `dueDate`, and `warning`.
- [Get tasks by user ID](api/get-tasks-by-user-api-reference.md)
  explains how to filter tasks and interpret the response.
