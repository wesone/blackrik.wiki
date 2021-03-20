# Blackrik
Visibility | Properties
:---: | :---
public static |     [ADAPTERS](Blackrik#ADAPTERS)<br>An object with default adapters to use for read models, sagas, event store, event bus
public static |     [HTTP_METHODS](Blackrik#HTTP_METHODS)<br>Available HTTP methods to use inside `routes` for custom API routes
public static |     [ERRORS](Blackrik#ERRORS)<br>An object containing default errors to throw
public |     [constructor](Blackrik#constructor)(...configs: object)
public |     async [start](Blackrik#start)()<br>Initializes the application and starts the server
public |     async [executeCommand](Blackrik#executeCommand)(command: object, ?causationEvent: object): boolean<br>Calls a command
public |     // async [scheduleCommand](Blackrik#scheduleCommand)()<br>
public |     async [executeQuery](Blackrik#executeQuery)(readModel: string, resolver: string, ?query: object): mixed<br>Performs a query on a resolver

# Config
To create a new Blackrik instance you have to provide a config (`new Blackrik(config)`).
Optionally you can provide multiple configs that will be merged (`new Blackrik(config1, config2)`).
A config consists of the following properties:

## Aggregates
An array of objects where each object represents an aggregate.  
Each aggregate needs to have a unique `name`, `commands` and a `projection`.  

Example:
```javascript
aggregates: [
    {
        name: 'user',
        commands: require('./aggregates/user.commands'),
        projection: require('./aggregates/user.projection')
    },
    {
        name: 'project',
        commands: require('./aggregates/project.commands'),
        projection: require('./aggregates/project.projection')
    }
]
```

## ReadModels
An array of objects where each object represents a read model.  
Each read model needs to have a unique `name`, a `projection` and `resolvers`.  
The projection and the resolvers depend on a store that is accessed through an adapter (if your store is a MySQL database, you need an adapter to that database).
By default the adapter `'default'` will be used.  
You can reference any adapter from the [ReadModelStoreAdapters](API-Reference#ReadModelStoreAdapters) object.

Example:
```javascript
readModels: [
    {
        name: 'users',
        projection: require('./readModels/users.projection'),
        resolvers: require('./readModels/users.resolvers'),
    },
    {
        name: 'projects',
        projection: require('./readModels/projects.projection'),
        resolvers: require('./readModels/projects.resolvers'),
        adapter: 'MyCustomAdapter'
    }
]
```

## Sagas
An array of objects where each object represents a saga (also called process manager).  
Each saga needs to have a `name` and a `source`.  
The name needs to be unique across all saga and read models.  
Just like [read models](API-Reference#ReadModels), sagas depend on a store that is accessed through an adapter.  
By default the adapter `'default'` will be used.  
You can reference any adapter from the [ReadModelStoreAdapters](API-Reference#ReadModelStoreAdapters) object.

Example:
```javascript
sagas: [
    {
        name: 'saga-users',
        source: require('./sagas/users'),
        adapter: 'default'
    }
]
```

## ReadModelStoreAdapters
Example:
```javascript
readModelStoreAdapters: {
    default: {
        module: Blackrik.ADAPTERS.READMODELSTORE.MySQL
        args: {
            host: 'localhost',
            database: 'readmodelstore',
            user: 'root',
            password: 'WOE8V9H0$u.@H2sj3&.gto#1L5qjUoJT' // example password
        }
    },
    MyCustomAdapter: {
        module: __dirname + '/MyCustomAdapter'
    },
}
```

## EventStoreAdapter
Example:
```javascript
eventStoreAdapter: {
    module: Blackrik.ADAPTERS.EVENTSTORE.MySQL
    args: {
        host: 'localhost',
        database: 'eventstore',
        user: 'root',
        password: 'WOE8V9H0$u.@H2sj3&.gto#1L5qjUoJT' // example password
    }
}
```

## EventBusAdapter
Example:
```javascript
eventBusAdapter: {
    module: Blackrik.ADAPTERS.EVENTBUS.Kafka
    args: {
        brokers: ['localhost:9092']
    }
}
```

## Server

### Config

### Middlewares

### Routes




# Aggregates

## Commands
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

## Projection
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

# ReadModels

## Projection
Example:
```javascript
module.exports = {
    init: async store => {
        await store.defineTable('Users', {
            id: {
                type: 'uuid',
                primaryKey: true
            },
            email: {
                type: 'String'
            },
            name: {
                type: 'String'
            },
            createdAt: {
                type: 'Date'
            },
            updatedAt: {
                type: 'Date'
            }
        });
    },
    'USER_CREATED': async (store, event) => {
        const createdAt = new Date(event.timestamp);
        await store.insert(
            'Users',
            {
                id: event.aggregateId,
                email: event.payload.email,
                name: event.payload.name,
                createdAt,
                updatedAt: createdAt
            }
        );
    },
    'USER_UPDATED': async (store, {aggregateId: id, timestamp, payload: {name}}) => {
        await store.update(
            'Users',
            {id}, 
            {
                name,
                updatedAt: new Date(timestamp)
            }
        );
    }
};
```

## Resolvers
Example:
```javascript
module.exports = {
    get: async (store, args) => {
        return await store.findOne('Users', {id: args.id});
    },
    list: async (store, {ids}) => {
        return await store.find('Users', {
            id: {
                $or: ids
            }
        });
    }
};
```

# Sagas
Example:
```javascript
module.exports = {
    handlers: {
        init: async store => {
            await store.defineTable('EmailAddresses', {
                email: {
                    type: 'String',
                    primaryKey: true
                }
            });
            return {
                noopSideEffectsOnReplay: true
            };
        },
        'USER_CREATED': async (store, event, sideEffects) => {
            const email = event.payload.email;
            if(!await store.findOne('EmailAddresses', {email}))
                sideEffects.sendRegistrationMail(email);
        }
    },
    sideEffects: {
        sendRegistrationMail: email => {
            console.log('Send registration email to', email);
        }
    }
};
```
