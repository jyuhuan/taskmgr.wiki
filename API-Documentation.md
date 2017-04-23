## Overview

This page summarizes the most frequently used APIs provided by the TaskMgr server. All APIs can be accessed at the route `hostname:port/task/`.  

### Responses
We adopt the [__JSON API__](http://jsonapi.org) convention for response. The content type should be  __application/vnd.api+json__.

#### Success Message

#### Error Messages


### Task CRUD

#### Creation

- `POST /tasks` creates a new task. The ID of the new task will be returned. The properties of the task can be set by putting key-value pairs (such as `{ name: "My New Task" }`) in the POST request body. 


#### Reading

- `GET /tasks/<id>` returns the task with all of its properties. 

- `GET /tasks/<id>/<property>` returns some property of the task. Currently supported:

  - `GET /tasks/<id>/name`
  - `GET /tasks/<id>/description`
  - `GET /tasks/<id>/progress`
  - `GET /tasks/<id>/steps`
  - `GET /tasks/<id>/max`
  

#### Updating
General methods for the properties

#### Deletion
Deleting a task is not currently supported. Ideally, it would be something of the following form:

`DELETE /tasks/<id>`

