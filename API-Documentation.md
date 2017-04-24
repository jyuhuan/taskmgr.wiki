## Overview

This page summarizes the most frequently used APIs provided by the TaskMgr server. All APIs can be accessed at the route `hostname:port/tasks/xxx`. 

> __Example__
> 
> Assume the server is run on `localhost` at port `3000`. 
>
> Create a new task named "New Task" which has 100 as the maximum number of steps: 
> 
> `POST http://localhost:3000/tasks/` with `{ name: "New Task", max: 100 }` as body.
>
> The number of steps in the task will be initialized to 0 automatically. The return message should be
>
> ```json
> { 
>   "status": "success", 
>   "data": 123
> }
> ```
> 
> Which means that our task is created successfully, and its ID is `123`. 
>
> To update the progress to 5 steps:
>
> `PUT http://localhost:3000/tasks/123/progress` with `{ val: 5 }` as body.
>
> To mark the task as done:
>
> `PUT http://localhost:3000/tasks/123/done` with `{ val: true }` as body. 
>
> This sets the `steps` of the task to `max`. 
> 

## Responses
### Success Message
```json
{
  "status": "success",
  "data": { "name": "Name of Some Task" }
}
```

The exact format of the `data` field varies with each method. 

### Failure Messages
```json
{
  "status": "failure",
  "code": 1
}
```

The meaning of the code can be obtained by calling `TaskMgr.errorMessageOf(1)` in the client. We use error code to avoid sending strings repeatedly. 


## Task CRUD

### Creation

- `POST /tasks` creates a new task. The ID of the new task will be returned. The properties of the task can be set by putting key-value pairs (such as `{ name: "My New Task" }`) in the POST request body. 
  
  Example response:

  ```json
  "data": 123
  ```

  The integer `123` is the ID of the newly created task. 

### Reading

- `GET /tasks` returns the list of tasks.

  ```json
  "data": [
    {
      "id": 1,
      "name": "Some Task",
      "description": "The description of Some Task",
      "steps": 12,
      "max": 100
    },
    {
      "id": 2,
      "name": "Task Blah",
      "description": "The description of Task Blah",
      "steps": 432,
      "max": 10000
    },
    {
      "id": 3,
      "name": "My Task",
      "description": "The description of My Task",
      "steps": 4,
      "max": 5
    }
  ]
  ```

- `GET /tasks/<id>` returns the task with all of its properties. 

  ```json
  "data": {
    "id": 123,
    "name": "Name of Some Task",
    "description": "The description of some kind of task",
    "steps": 12,
    "max": 100
  }
  ```

- `GET /tasks/<id>/<property>` returns some property of the task. Currently supported:

  - `GET /tasks/<id>/name` gets the name of the task.
    ```json
    "data": "Name of Some Task"
    ```

  - `GET /tasks/<id>/description` gets the description of the task.
    ```json
    "data": "The description of some kind of task"
    ```

  - `GET /tasks/<id>/steps` gets the current number of steps of the task. 
    ```json
    "data": 12
    ```

  - `GET /tasks/<id>/max` gets the maximum number of steps in the task.
    ```json
    "data": 100
    ```

  - `GET /tasks/<id>/progress` gets the computed progress of the task as a real number between 0 and 1, which equals to `steps` divided by `max`. 
    ```json
    "data": 0.12
    ```

  - `GET /tasks/<id>/done` gets whether the progress is done. Returns true if `steps` is equal to `max`. Otherwise, this will return false. 
    ```json
    "data": true
    ```

### Updating

- `PUT /tasks/<id>` modifies a current task with the given `id`. The properties to modify and their new values should be specified in the request body.

- `PUT /tasks/<id>/<property>` modifies a specific `property` of the task with the given `id`. Currently support:

  - `PUT /tasks/<id>/name` sets the name of the task.
  - `PUT /tasks/<id>/description` sets the description of the task.
  - `PUT /tasks/<id>/steps` sets the current number of steps of the task. 
  - `PUT /tasks/<id>/max` sets the maximum number of steps in the task.
  - `PUT /tasks/<id>/done` marks the task as done. This sets `steps` to be the same value as `max`.

### Deletion
Deleting a task is not currently supported. Ideally, it would be something of the following form:

`DELETE /tasks/<id>`