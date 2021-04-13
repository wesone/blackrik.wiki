# Blackrik
Visibility | Property
:---: | :---
public static |     [ADAPTERS](Blackrik#ADAPTERS)<br>An object with default adapters to use for read models, sagas, event store, event bus
public static |     [HTTP_METHODS](Blackrik#HTTP_METHODS)<br>Available HTTP methods to use inside [routes](Config#Routes) for custom API routes
public static |     [ERRORS](Blackrik#ERRORS)<br>An object containing default errors to throw
public |     [constructor](Blackrik#constructor)(...[configs](Config): object)
public |     async [start](Blackrik#start)()<br>Initializes the application and starts the server
public |     async [executeCommand](Blackrik#executeCommand)(command: object): boolean<br>Calls a command
public |     async [scheduleCommand](Blackrik#scheduleCommand)(timestamp: number, command: object): boolean<br>Delays a command execution
public |     async [executeQuery](Blackrik#executeQuery)(readModel: string, resolver: string, ?query: object): mixed<br>Performs a query on a resolver

# Config
Property | Type | Attribute | Description
:--- | :--- | :--- | :---
[aggregates](Config#aggregates) | array | | An array of aggregate definitions
[readModels](Config#readModels) | array | | An array of read model definitions
[sagas](Config#sagas) | array | | An array of saga definitions
[adapter](Config#adapter) | string | optional<br>default: `'default'` | A read model adapter to be used by the framework
[readModelStoreAdapters](Config#readModelStoreAdapters) | object | | An object containing available read model store adapter definitions
[eventStoreAdapter](Config#eventStoreAdapter) | object | | An event store adapter definition
[eventBusAdapter](Config#eventBusAdapter) | object | | An event bus adapter definition
[contextProvider](Config#contextProvider) | function | | A function to create a custom context for commands and queries
[server](Config#server) | object | optional | An object containing additional properties for the server
[server.config](Config#config) | object | optional | A config used by the server
[server.middlewares](Config#middlewares) | array | optional | An array of middlewares for the server
[server.routes](Config#routes) | array | optional | An array of additional routes

# ReadModelStoreAdapter
Visibility | Property
:---: | :---
public |     async [defineTable](ReadModelStoreAdapter#defineTable)(name: string, scheme: object, ?options: object): boolean<br>Defines a table and it's structure
public |     async [dropTable](ReadModelStoreAdapter#dropTable)(name: string)<br>Deletes the specified table
public |     async [find](ReadModelStoreAdapter#find)(name: string, ?conditions: object, ?queryOptions: object): array<br>Loads entries from the store
public |     async [findOne](ReadModelStoreAdapter#findOne)(name: string, ?conditions: object, ?queryOptions: object): object \| null<br>Loads a single entry from the store
public |     async [count](ReadModelStoreAdapter#count)(name: string, ?conditions: object, ?queryOptions: object): number<br>Returns the amount of found entries
public |     async [insert](ReadModelStoreAdapter#insert)(name: string, data: object): boolean<br>Inserts a new entry into the table
public |     async [update](ReadModelStoreAdapter#update)(name: string, conditions: object, data: object): number<br>Updates entries in the table
public |     async [delete](ReadModelStoreAdapter#delete)(name: string, conditions: object): number<br>Deletes entries from the table

# EventStoreAdapter
Visibility | Property
:---: | :---
public |     async [init](EventStoreAdapter#init)()<br>Initializes the adapter
public |     async [save](EventStoreAdapter#save)(event: object): int \| false<br>Saves an event
public |     async [load](EventStoreAdapter#load)(filter: object): object<br>Loads events

# EventBusAdapter
Visibility | Property
:---: | :---
public |     async [init](EventBusAdapter#init)()<br>Initializes the adapter
public |     async [start](EventBusAdapter#start)()<br>Starts the event bus
public |     async [subscribe](EventBusAdapter#subscribe)(name: string, type: string, callback: function)<br>Subscribes to an event
public |     async [publish](EventBusAdapter#publish)(name: string, event: object): boolean<br>Publishes an event

# HTTP API
Method| Path | Description
:--- | :--- | :---
POST |    [/commands](HTTP-API#Commands) | To execute commands via HTTP
GET |    [/query/:readModel/:resolver](HTTP-API#Query) | To query read models via HTTP
