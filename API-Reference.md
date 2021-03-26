# Blackrik
Visibility | Property
:---: | :---
public static |     [ADAPTERS](Blackrik#ADAPTERS)<br>An object with default adapters to use for read models, sagas, event store, event bus
public static |     [HTTP_METHODS](Blackrik#HTTP_METHODS)<br>Available HTTP methods to use inside [routes](Config#Routes) for custom API routes
public static |     [ERRORS](Blackrik#ERRORS)<br>An object containing default errors to throw
public |     [constructor](Blackrik#constructor)(...[configs](Config): object)
public |     async [start](Blackrik#start)()<br>Initializes the application and starts the server
public |     async [executeCommand](Blackrik#executeCommand)(command: object, ?causationEvent: object): boolean<br>Calls a command
public |     async [scheduleCommand](Blackrik#scheduleCommand)(timestamp: number, command: object, ?causationEvent: object): boolean<br>Delays a command execution
public |     async [executeQuery](Blackrik#executeQuery)(readModel: string, resolver: string, ?query: object): mixed<br>Performs a query on a resolver

# Config
Property | Type | Attribute | Description
:--- | :--- | :--- | :---
[aggregates](Config#aggregates) | array | | 
[readModels](Config#readModels) | array | | 
[sagas](Config#sagas) | array | | 
[adapter](Config#adapter) | string | optional<br>default: `'default'` | 
[readModelStoreAdapters](Config#readModelStoreAdapters) | object | | 
[eventStoreAdapter](Config#eventStoreAdapter) | object | | 
[eventBusAdapter](Config#eventBusAdapter) | object | | 
[server](Config#server) | object | optional | 
[server.config](Config#config) | object | optional | 
[server.middlewares](Config#middlewares) | array | optional | 
[server.routes](Config#routes) | array | optional | 

# ReadModelStoreAdapter
Visibility | Property
:---: | :---
public |     async [defineTable](ReadModelStoreAdapter#defineTable)(name: string, scheme: options, ?options: options): boolean<br>Defines a table and it's structure
public |     async [dropTable](ReadModelStoreAdapter#dropTable)(name: string)<br>Deletes the specified table
public |     async [find](ReadModelStoreAdapter#find)(name: string, ?conditions: object, ?queryOptions: object): array<br>Loads entries from the store
public |     async [findOne](ReadModelStoreAdapter#findOne)(name: string, ?conditions: object, ?queryOptions: object): object \| null<br>Loads a single entry from the store
public |     async [count](ReadModelStoreAdapter#count)(name: string, ?conditions: object, ?queryOptions: object): Number<br>Returns the amount of found entries
public |     async [insert](ReadModelStoreAdapter#insert)(name: string, data: object): boolean<br>Inserts a new entry into the table
public |     async [update](ReadModelStoreAdapter#update)(name: string, conditions: object, data: object): Number<br>Updates entries in the table
public |     async [delete](ReadModelStoreAdapter#delete)(name: string, conditions: object): Number<br>Deletes entries from the table

# EventStoreAdapter
Visibility | Property
:---: | :---
public |     async [init](EventStoreAdapter#init)()<br>Initializes the adapter
public |     async [save](EventStoreAdapter#save)(event: object): int<br>Saves an event
public |     async [load](EventStoreAdapter#load)(filter: object): object<br>Loads events

# EventBusAdapter
Visibility | Property
:---: | :---
public |     async [init](EventBusAdapter#init)()<br>Initializes the adapter
public |     async [start](EventBusAdapter#start)()<br>Starts the event bus
public |     async [subscribe](EventBusAdapter#subscribe)(name: string, type: string, callback: Function)<br>Subscribes to an event
public |     async [publish](EventBusAdapter#publish)(name: string, event: object): boolean<br>Publishes an event

# HTTP API
Method| Path
:--- | :---
POST |    [/commands](HTTP-API#Commands)
GET |    [/query/:readModel/:resolver](HTTP-API#Query)
