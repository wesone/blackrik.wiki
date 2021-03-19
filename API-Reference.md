# Aggregates
Example:
```javascript
aggregates: [
    {
        name: 'user',
        commands: require('./aggregates/user.commands'),
        projection: require('./aggregates/user.projection')
    }
]
```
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
Example:
```javascript
readModels: [
    {
        name: 'users',
        projection: require('./readModels/users.projection'),
        resolvers: require('./readModels/users.resolvers'),
        adapter: 'default'
    }
]
```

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
sagas: [
    {
        name: 'saga-users',
        source: require('./sagas/users'),
        adapter: 'default'
    }
]
```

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
