# Introduction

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

# Handlers

## init
To prepare the persistence, the handlers can have a function called `init` that receives the `store` that is used to create tables or update their schemes.  

### Return
init can optionally return an object that holds a config
Property | Type | Attribute | Description
:--- | :--- | :--- | :---
noopSideEffectsOnReplay | boolean | optional<br>default: `true` | In case the tables of the projection do not exist yet or their scheme changed, all events the handlers listen for will be replayed. The replay will cause the handlers to be executed even though the events aren't new. In that case all side effects will be transformed to no-operation functions (actually empty functions that will do nothing). To make side effects execute normally use<br>`noopSideEffectsOnReplay: false`

# SideEffects