# Introduction

# API

## defineTable(tableName, fieldDefinitions, options)

Parameter | Type | Required | Description
:--- | :--- | :--- | :---
tableName | string | True | The name of the Table it may create.
fieldDefinitions | object | True | An object containing the names, datatypes and other options for the table fields. See: [fieldDefinitions](ReadModelStoreAdapter#fieldDefinitions)
options | object | False | Options to control the definition behavior. Default: `{triggerReplay: true}` See: [Options Properties](ReadModelStoreAdapter#options-properties)

### fieldDefinitions

`fieldDefinitions` consist of key/object pairs.
The key is the name of field/Column

Key | Type | Required | Description
:--- | :--- | :--- | :---
type | string | True | Type of the field. Can be one of the following: `String`, `Text`, `Boolean`, `Integer`, `Bigint`, `Float`, `Double`, `Date`, `Timestamp`, `uuid`
primaryKey | Boolean | False | Sets the field as Primary key
unique | Boolean | False | Sets a unique index
autoIncrement | Boolean | False | Sets a autoincrement index
allowNull | Boolean | False | Allows null values
defaultValue | String\|Number | False | Default value

### Options Properties

Name | Type | Required | Default | Description
:--- | :--- | :--- | :--- | :---
triggerReplay | boolean | False | True | If set to True, the adapter will check the table and compares the current table schema with the provided `fieldDefinitions`. If the adapter detects a change, it will drop and recreates the table with the new `fieldDefinitions`. When the `defineTable` method is called inside the readModel `init` method, Blackrik will then trigger a replay. Set `triggerReplay` to `false`, if you only want to create the table if it not exists.

### Example

```javascript
await store.defineTable(tableName, {
  id: {
    type: 'Integer',
    primaryKey: true,
    autoIncrement: true,
  },
  test: {
    type: 'String',
  }
});
```

## dropTable(tableName)
Deletes the table with `tableName`

## find(tableName, conditions, queryOptions)

Parameter | Type | Required | Description
:--- | :--- | :--- | :---
tableName | string | True | The name of the Table.
conditions | object | False | An object with conditions. See: [conditions](ReadModelStoreAdapter#conditions)
queryOptions | object | False | Additional options that affect the query. See: [queryOptions](ReadModelStoreAdapter#queryOptions)

### conditions

A condition can have the following forms:
- `{fieldName: value}`
- `{fieldName: {operator}}`
- `{logicalOperator: [operators]}`

List of operators:
Operator | Type | Description
:--- | :--- | :--- 
$eq | Comparison | a == b
$ne  | Comparison | a != b
$gt | Comparison | a > b
$gte | Comparison | a >= b
$lt | Comparison | a < b
$lte | Comparison | a <= b
$is | Comparison | a IS b
$isNot | Comparison | a IS NOT b
$like | Comparison | a LIKE b
$in | Comparison | a IN [b,c,d]
$and | Logic | a AND b
$or | Logic | a OR b
$not | Logic | !(a AND b)
$nor | Logic | !(a OR b)

### queryOptions

Key | Type | Description
:--- | :--- | :---
fields | array | Select wich fields should be returned. Default is: `*`
sort | object | Sort result. Object with keys as field name and values with `1` for ascending order and `-1` for descending order.
limit | number | Limit results to number. 
offset | number | Offsets results to number.
distinct | boolean | Select distinct.

### Examples

```javascript
await store.find(tableName, {
    createdAt: {
        $and: {
            $gt: '2021-12-17 02:24:00',
            $lte: '2021-12-31 23:59:59',
        } 
    },
    userId,
},
{
    fields: ['userId', 'createdAt', 'name'],
    sort: {createdAt: -1},
    limit: 10,
    offset: 100
});

await store.find(tableName, {
    $or: [
        {name: {$like: 'J%'}, createdAt: {$lte: '2021-12-17 02:24:00'}},
        {name: {$like: 'H%'}, createdAt: {$gt: '2021-12-17 02:24:00'}}
    ]
});
```

## findOne(tableName, conditions, queryOptions)
Convenience method for `find`

Returns only the first result. Sets `limit:1`to queryOptions

## count(tableName, conditions, queryOptions)
Convenience method for `find`

Returns the number of results

## insert(tableName, data)

## update(tableName, conditions, data)

## delete(tableName, conditions)

## beginTransaction()

## commit()

## rollback()