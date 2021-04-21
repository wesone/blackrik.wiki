# Introduction
Workflows are able to depict complex or long-running business logic that have their own state. They react to events, performing transitions from one step to another and executing actions.

A workflow is a state machine whose transitions are caused by events. Whenever a workflow transitions, it is able to run actions. Conditions and loops can be created by defining multiple transitions with different target steps.


# Workflow identifier
A workflow needs to be identified in order to load the correct state. For simple workflows that processes only events from one aggregate type it is usually the `aggregateId`. When different aggregate types are involved you need to find a common denominator and provide a custom `idHandler` function.

For example:

```javascript
(event) => {
	if(event.type === 'USER_CREATED')
		return event.aggregateId;
	
	return event.payload.userRef;
}
```

 By default, a workflow is using the `aggregateId`.

# Transitions
Each step in a workflow can define transitions. These transitions are triggered by events. You can also define events that are only processed inside the workflow to execute a transition without the need of an external event. The `done` event can be used to mark the workflow as finished. The next event will cause the creation of a new state and therefore the workflow will start at the initial state again.

# Rollback
For each step you can define a rollback action that can execute compensation actions such as cancelling an order or sending a command to notify the system of a failed business case.
These rollback actions are executed in reverse order.

![image](https://user-images.githubusercontent.com/55196856/115556239-bf28d480-a2b0-11eb-968b-9bcd55ad4ff1.png)

# Configuration

### config object
Key | Type | Attribute | Description
:--- | :--- | :--- | :---
name | string | | The name of the workflow. Must be unique
version | number | optional | A version number to differentiate between workflow changes that results in incompatible states
idHandler | function | optional | Function to determine the workflow identifier
initial | string | | Name of the initial step
context | object | optional | Set Initial context
steps | object | | Step configurations

### step config

Key | Type | Attribute | Description
:--- | :--- | :--- | :---
actions | array | optional | Array of functions to be executed on step entry
rollbackAction | function | optional | Function to run compensation actions 
on | object | optional | Define transitions from this step to another. Key/Value pairs with event type as key and target step name as value

### action signatures
```async action(workflow)```
```async rollback(rollbackWorkflow)```
### action workflow object
Key | Type | Description
:--- | :--- | :---
context | object | The current workflow context. All changes to this will be saved
currentEvent | object | The event that triggered this transition
history | array | All processed events in ascending order
transition | function | Can be used to transition to another step. The transition will be executed after all actions are completed
rollback | function | Trigger a rollback. All rollback actions will be executed and the workflow transitions to the done state. This will happen immediately.
sideEffects | object | Gives access to all framework sideeffects such as `executeCommand` and `scheduleCommand`
store | object | The underlying store that is used to save the workflow state

### rollback workflow object
Same as `action workflow object` but you don't have access to the `transition()` and `rollback()` functions.

### Example

In this example we give the user the option to revert to the old email-address if it has changed.

![image](https://user-images.githubusercontent.com/55196856/115555769-30b45300-a2b0-11eb-842e-05979111cd63.png)

```javascript
const config = {
    name: 'UserEmailChange',
    version: 1,
    initial: 'init',
    context: { changeCount: 0 },
    steps: {
        init:{
            on: {
                [USER_CREATED]: 'newUser'
            }
        },
        newUser: {
            actions: [saveEmailAddress],
            on: {
                [USER_UPDATED]: 'change',
                [USER_REJECTED]: 'done',
            }
        },
        change: {
            actions: [updateMail, sendConfirmationMail],
            on: {
                [USER_UPDATED]: 'change',
                [USER_MAIL_CHANGE_REVERTED]: 'restore',
                [USER_REJECTED]: 'done',
            }
        },
        restore: {
            actions: [restoreEmailAddress],
            on: {
                [USER_REJECTED]: 'done',
                [USER_UPDATED]: 'change',
            }
        },
    }
};
```

The complete example can be found: [here](https://github.com/wesone/blackrik/tree/master/examples/workflow)