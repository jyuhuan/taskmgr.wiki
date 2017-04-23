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

  - `GET /tasks/<id>/name` gets the name of the task.
  - `GET /tasks/<id>/description` gets the description of the task.
  - `GET /tasks/<id>/steps` gets the current number of steps of the task. 
  - `GET /tasks/<id>/max` gets the maximum number of steps in the task.
  - `GET /tasks/<id>/progress` gets the computed progress of the task as a real number between 0 and 1, which equals to `steps` divided by `max`. 
  

#### Updating
General methods for the properties

#### Deletion
Deleting a task is not currently supported. Ideally, it would be something of the following form:

`DELETE /tasks/<id>`

