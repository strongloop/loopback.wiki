_I've been through a lot of documentation and examples, but there are issues where the examples don't go far enough, or are based on the 1.x version of loopback and are out of date, so I'm hoping this is a good place to share best practices and common use cases when using the latest version of loopback._

_UPDATE 9/7/14: I'm giving up :( This project has interesting parts, but it feels very immature and poorly documented. I'm sure that I'm partly to blame for my wasted 2 weeks messing with it, but my progress has been very slow getting these rather simple features setup, and I don't have time to read and understand the source code each time I keep getting stuck. Maybe someone else can pickup the torch and move this forward?_

# Use Case: A Todo App #

Users basically need to be able to login, create-edit-delete-list their own todo items (only when authenticated), and then logout.

## User authentication ##
loopback-component-passport is available that adds passport support into loopback, including local (username and pw), google, facebook, etc. 

## Create the Todo Model ##

We can simply create a common/models/todo.json file like so:
````
{
  "name": "Todo",
  "plural": "Todos",
  "base": "PersistedModel",
  "strict": true,
  "properties": {
    "title": {
      "type": "string",
      "required": true,
      "lowercase": true,
      "trim": true
    },
    "description": {
      "type": "string"
    },
    "created": {
      "type": "date"
    }
  }
}
````

## Extending the User model to add a relationship to todos ##
There doesn't seem to be a "good" way to extend the built in modules. You can extend them by creating a new model that has a built in model "base"

## Restricting access to only the user's todos ##

## Locking down the rest of the API ##

