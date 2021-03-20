# Introduction


# Projection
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

# Resolvers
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