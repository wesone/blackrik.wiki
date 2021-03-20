# ADAPTERS
An object containing the default adapters that can be used inside read model store adapters, event store adapter, event bus adapter.
```javascript
{
    EVENTBUS: {
        Kafka
    },
    EVENTSTORE: {
        MySQL
    },
    READMODELSTORE: {
        MySQL
    }
}
```
Example:
```javascript
eventBusAdapter: {
    module: Blackrik.ADAPTERS.EVENTBUS.Kafka
    args: {
        brokers: ['localhost:9092']
    }
}
```

# HTTP_METHODS
An array that contains the available HTTP methods for the routes array. These are the same values used by [Express](https://expressjs.com).  
When used inside the routes array lower or upper case does not matter.
```javascript
[
    'head',
    'options',
    'get',
    'post',
    'put',
    'patch',
    'delete',
    'all'
]
```
Example:
```javascript
routes: [
    {
        method: 'GET',
        path: '/test',
        callback: (req, res) => {
            console.log('CALLED /test');
        }
    },
    {
        method: 'post',
        path: '/test2',
        callback: (req, res) => {
            console.log('CALLED /test2');
        }
    }
]
```

# ERRORS
An object containing default errors that can be used inside the application to throw the right exceptions.  
Each error has a `message` and a `code` (that represents a [HTTP status code](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes)).  
You are free to provide a custom message to the constructor that overrides the default message.  
You can add a custom code to `BaseError` as the second parameter of the constructor.
```
BaseError // 500 Internal Error
BadRequestError // 400 Bad Request
UnauthorizedError // 401 Unauthorized
ForbiddenError // 403 Forbidden
NotFoundError // 404 Not Found
ConflictError // 409 Conflict
```
Example:
```javascript
const {BadRequestError, BaseError} = require('blackrik').ERRORS

if(!isValidRequest())
    throw new BadRequestError();
if(username.startsWith('42'))
    throw new BadRequestError('Usernames can not start with 42');
if(userWantsCoffee())
    throw new BaseError('I\'m a teapot', 418);
```

# constructor
Creates a new Blackrik instance.

# start

# executeCommand

# scheduleCommand

# executeQuery