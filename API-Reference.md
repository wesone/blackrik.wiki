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
public |     async [defineTable](ReadModelStoreAdapter#defineTable)()<br>
public |     async [dropTable](ReadModelStoreAdapter#dropTable)()<br>
public |     async [insert](ReadModelStoreAdapter#insert)()<br>
public |     async [update](ReadModelStoreAdapter#update)()<br>
public |     async [find](ReadModelStoreAdapter#find)()<br>
public |     async [findOne](ReadModelStoreAdapter#findOne)()<br>
public |     async [count](ReadModelStoreAdapter#count)()<br>
public |     async [delete](ReadModelStoreAdapter#delete)()<br>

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
