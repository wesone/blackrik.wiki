# constructor
`constructor(config: object)`  
Creates a new EventStore instance based on the provided [config](Config).  
Example:
```javascript
const EventStore = require('./src/adapters/eventstore-mysql');
const eventStore = new EventStore({
    // ...
});
```

# init
`init(): boolean`  
Initializes the adapter. Creates a connection to the database server. Creates a new database, if necessary. Checks the schema of the event table, if it already exists. Creates a new event table, if necessary.

### Return
`true` if the initialization was successful. Otherwise `false`. Possibly an error is thrown.

# save
`save(event: object): int`  
Saves the event passed to it.

### Parameters
Name| Type | Attribute | Description
:--- | :--- | :--- | :---
event | object | | The event to be saved

### Return
`int` The ID that the event got in the database.

Example:
```javascript
const Event = require('./src/core/Event');
const event = new Event({
    aggregateId: 'testAggregateId',
    aggregateVersion: 0,
    type: 'testType',
    timestamp: Date.now(),
    correlationId: 'testCorrelationId',
    causationId: 'testCausationId',
    payload: JSON.stringify({ test: 'testPayload'})
});
const result = await eventStore.save(event.toJSON());
console.log(result);
```

# load
`load(filter: object): object`  
Fetches all events from the EventStore that match the passed filters.

### Parameters
Name| Type | Attribute | Description
:--- | :--- | :--- | :---
filter | object | | One object with all conditions 

### Return
An `object` with two keys.
The key `events` contains an array with all possible events.
The key `cursor` contains an `int` which can be used for scrolling.

Example:
```javascript
const result = await eventStore.load({
    aggregateIds: [
        'testAggregateId'
    ],
    types: [
        'testType'
    ],
    since: 1615878000000,
    until: Date.now(),
    limit: 5,
    cursor: null
});
console.log(result);
```

# close
`close(): boolean`  
Securely closes all open connections to the database server.

### Return
`true` if the connections are closed successful. Otherwise `false`. Possibly an error is thrown.