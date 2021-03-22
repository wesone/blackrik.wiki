# Introduction

# API

## defineTable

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