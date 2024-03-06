## Overview
Graph representing main operations happening at bot application is available [here](https://github.com/runbotics/runbotics/wiki/Architecture#desktop-1).

### Action Handler
Every action has its corresponding `Action Handler` that validates parameters and executes desired operations.

Each handler **must** extend RunBotics' abstract class. There are 2 types of action handlers `Stateless Action Handler` and `Stateful Action Handler` that are a part of `runbotics-sdk` package. As name might suggest, stateless handler **does not** preserve any information between actions in the process and stateful **does**. The way and type of a state is up to the developer to implement, abstract class provides `tearDown` abstract method that will be triggered whenever process execution is finished. Stateless action handler class instance is purged after every action and recreated when requested.

### Collection

RunBotics divides bots into collections. It allows to:
* limit the pool of bots in which application will look for bot to execute the process
* hide bots from unprivileged users

Every bot in order to be connected to the application need to have configured collection identifier `RUNBOTICS_BOT_COLLECTION` which will be validated at the connection attempt.

Creation and bots' collections management is available on **Bots > Collections**.

### System

The process of bot searching for RunBotics process execution consists also of bot system property. Bot's system is automatically detected at application start phase and passed to `scheduler` at connection attempt. Defined in process configuration system limits pool of bots in the collection.

### Required Envs

`RUNBOTICS_ENTRYPOINT_URL` - address to proxy which handles requests to `runbotics-orchestrator` app

`RUNBOTICS_SCHEDULER_ENTRYPOINT_URL` - address to `scheduler` app when no http server is available

`RUNBOTICS_INSTALLATION_ID` - bot's name displayed in the app, must be unique

`RUNBOTICS_USERNAME` - username of the user, used for authentication

`RUNBOTICS_PASSWORD` - password of the user, used for authentication

`RUNBOTICS_BOT_COLLECTION` - bots collection id, bot will be assigned to it

---

`CHROME_ADDRESS` - address to selenium/standalone-chrome docker container

OR

`CFG_FIREFOX_BIN` - path to firefox bin file on machine 

`CFG_GECKO_DRIVER` - driver path, available [here](https://github.com/runbotics/runbotics/tree/master/runbotics/runbotics-desktop/driver)

## Important Logic

### Modules
Bot application source code consists of:

* `Action Module` - a collection of all built-in action handlers
* `Websocket Module` - all logic responsible for handling and sending Websocket messages to `scheduler` service
* `Core Module` - main logic responsible for executing a process and delegating action execution to appropriate handlers

### [Runtime Service](https://github.com/runbotics/runbotics/tree/master/runbotics/runbotics-desktop/src/core/bpm/runtime)
1. Starts process execution
2. Creates and manages of bpmn engines (for main and child processes)
3. Handles engine, process, activity and flow events
4. Resolves actions input and delegates action execution
5. Terminates process
6. Assigns variables to the process runtime

### [Desktop Runner Service](https://github.com/runbotics/runbotics/tree/master/runbotics/runbotics-desktop/src/core/bpm/desktop-runner)

1. Loads external actions source code
2. Stores all available action handlers
3. Stores all active action handlers instances
4. Triggers teardown handlers methods

### [Expressions Class](https://github.com/runbotics/runbotics/blob/master/runbotics/runbotics-common/src/Expressions/index.ts)
Implementation can be found at `runbotics-common` package. Resolves variables' values provided for every action. Handles default `bpmn-engine` variables `${environment.variables.variableName}` and new `jexl` approach `#{variableName}`.

### [Custom Services](https://github.com/runbotics/runbotics/blob/master/runbotics/runbotics-desktop/src/core/bpm/CustomServices.ts)
Custom built-in functions injected to the `bpmn-engine` instance's state. Responsible for running frequently used snippets of code with parameters. More information can be found [here](https://github.com/runbotics/runbotics/wiki/Services).

### [Runtime Subscriptions Service](https://github.com/runbotics/runbotics/blob/master/runbotics/runbotics-desktop/src/core/websocket/bpmn/runtime-subscriptions.service.ts)
Implementation of `Process` and `Activity` update events consumers. Responsible for mapping occurred event into websocket messages and sending them to the `scheduler` service.

### [LoopSubProcess Class](https://github.com/runbotics/runbotics/blob/master/runbotics/runbotics-desktop/src/core/bpm/LoopSubProcessBehaviour.ts)
Overridden logic of native bpmn `subprocess` so it acts like a loop.

## External Actions

Bot application is capable of importing actions from external source. External action is a simple nodejs application that exports object that links action handler identifier prefix with it's implementation.

External actions repository maintained by RunBotics team is available [here](https://github.com/runbotics/runbotics-actions). Currently, to the `runbotics-actions` repository were moved actions that can be run on Windows OS only.

### Import

To import external action, environment variable `RUNBOTICS_EXTENSION_DIR` must be provided with path to directory in which external actions are present. At application initialization, bot will look for **directories** in which `node_modules`, `dist` and `package.json` will be available. Successfully imported actions directory will attach code based on exported object the pool of external action handlers.

#### Example
```md
+--- extensions
|   +--- office-actions
|   |   | dist/
|   |   | node_modules/
|   |   | package.json
|   +--- sap-actions
|   |   | dist/
|   |   | node_modules/
|   |   | package.json
|   +--- windows-actions
|   |   | dist/
|   |   | node_modules/
|   |   | package.json
```

### Example

```js
export default {
  'excel': ExcelActionHandler,
  'powerpoint': PowerPointActionHandler,
};
```

Action request with `script` property like `excel.createWorksheet` will be delegated to the `ExcelActionHandler` class instance.