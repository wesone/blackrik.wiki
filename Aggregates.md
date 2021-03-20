# Introduction


# Commands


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