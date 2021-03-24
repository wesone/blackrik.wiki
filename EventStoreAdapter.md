# Introduction


# init
`init(): boolean`  
Initializes the adapter. Creates a connection to the database server. Creates a new database, if necessary. Checks the schema of the event table, if it already exists. Creates a new event table, if necessary.

### Return
`true` if the initialization was successful. Otherwise it throws an error.

# save
`save(event: object): int`  
Saves the event passed to it.

### Parameters
Name| Type | Attribute | Description
:--- | :--- | :--- | :---
event | object | | The event to be saved

### Return
The ID as `int` that the event got in the database.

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
Name | Type | Attribute | Description
:--- | :--- | :--- | :---
filter | `object` | | One object with all conditions

### Filter
Key | Type | Attribute | Description
:--- | :--- | :--- | :---
aggregateIds | `array` | optional | An array of strings with the wanted aggregate IDs
types | `array` | optional | An array of strings with the wanted types
since | `int` | optional | A timestamp to exclude older events 
until | `int` | optional | A timestamp to exclude more recent events
limit | `int` | optional if cursor is not used | The number of events to be returned
cursor | `int\|null` | optional | The cursor to scroll if you use a limit

### Return
An `object` with the keys `events` and `cursor`.  
The key `events` contains an `array` with all possible events.
The key `cursor` contains an `int` which specifies the next value to scroll.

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

Example:
```javascript
await eventStore.close();
```

### Return
`true` if the connections are closed successful. Otherwise it throws an error.