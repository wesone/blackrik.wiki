# Introduction
An aggregate represents a state of a single unit inside your system (e.g. user).  
It consists of a name, [commands](Aggregates#Commands) and a [projection](Aggregates#Projection).
A specific instance of an aggregate (e.g. an actual user) is identified by `aggregateId`.

# Commands
A command is a request to change/update an aggregate's state (e.g. update the user's name).  
It can be triggered through the [HTTP API](HTTP-API#Commands) or locally through [executeCommand](Blackrik#executeCommand).

The actual callback that will be executed will receive 3 parameters.  
To reject a command (e.g. in case the validation of the payload failed) the callback can throw an [exception](Blackrik#ERRORS)

### Parameters
Parameter | Type | Attribute | Description
:--- | :--- | :--- | :---
command | object | | 
state | object | |
context | object | |

### Return
The callback may return an event.

Example:
```javascript
module.exports = {
    create: async (command, state, context) => {
        if(state.registered)
            throw new ConflictError('User already registered');

        const {payload} = command;

        if(!payload.email)
            throw new BadRequestError('Please give us your email address, so we can send spam');
        if(!payload.name)
            throw new BadRequestError('Please give us your name');

        return {
            type: 'USER_CREATED',
            payload
        };
    },
    update: async ({payload}, state, context) => {
        if(payload.email)
            throw new BadRequestError('You can not update your email address');
        if(!payload.name)
            throw new BadRequestError('Please give us your real name');

        return {
            type: 'USER_UPDATED',
            payload
        };
    }
};
```

# Projection


Example:
```javascript
module.exports = {
    init: () => ({
        registered: false
    }),
    'USER_CREATED': (state, event) => ({
        ...state,
        ...event.payload,
        registered: true
    }),
    'USER_UPDATED': (state, {payload}) => ({
        ...state,
        ...payload
    })
};
```