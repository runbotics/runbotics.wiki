## Overview

### Modeler 

Modeler is a canvas on which we build processes. Implementation is based on the `bpmn-js` library with our modifications. It can be found on the process build page. 

### Element/Shape

Due to the inconsistency of the modeler, we use these terms interchangeably. The shape is a single standalone element inside the modeler. The shape consists of a couple of elements including `businessObject`, element coordinates, element call reference, etc. An action connection is also an element.

### Action

An action is defined by RunBotics. It consists of
* unique id
* script (e.g. general.delay)
* action form
* action runner

Actions are defined inside `runbotics-orchestrator-ui/src/src-app/Actions` and using external actions.

### External Action

An external action is a type of action that is not defined at the `desktop` application. Source code is imported at `desktop` start-up stage in the form of nodejs libraries. The graphical representation used in the modeler's actions list is created at `Actions` page via [react-jsonschema-form](https://www.npmjs.com/package/@rjsf/core) package. All details on `Actions` page must match those defined in the action's source code.

### EventBus

EventBus is an object that emits and allows you to subscribe to specific events inside the modeler. Example:

```javascript
const bus = modeler.get('eventBus');
bus.on('commandStack.changed', (event) => console.log(event));
```

### CommandStack

An array with all the events that happened in the modeler while using the modeler. Example:

```javascript
const commandStack = modeler.get('commandStack');
console.log(commandStack)
```

### FlowElement

FlowElement is a connection element between action and/or bpmn events (arrows).

### BusinessObject

BusinessObject is the most important part of the element. Inside the business object we will find:
* actionId - RunBotics action identifier
* validationError - boolean, based on this block is colored
* ExtensionElements - see [here](#ExtensionElements)
* implementation - this is where the action is executed

### ExtensionElements

ExtensionElements store, among other things, `inputParameters` and `outputParameters`

### Parameters
`inputParameters` and `outputParameters` are part of the extension elements that store the data of the completed action form. Based on them modeler generates xml and validates the forms. Example.

```xml
<camunda:inputOutput>
  <camunda:inputParameter name="variable">car</camunda:inputParameter>
  <camunda:inputParameter name="value">1</camunda:inputParameter>
  <camunda:inputParameter name="script">variables.assign</camunda:inputParameter>
</camunda:inputOutput>
```

## Process Output

In the process, user can select **one** action, the output of which will be assigned to the process output object under `processOutput`. This value will be sent back to the external API that triggered process execution or presented to the user at UI.

Output property consists of the selected action's output and state of variables at the end of execution. Example:

```json
{
  "processOutput": "Robotic process automation (RPA) is a form of business process automation that is based on software robots (bots) or artificial intelligence (AI) agents. It is sometimes referred to as software robotics (not to be confused with robot software).",
  "variables": {
    "tempFolder": "/usr/src/app/runbotics-desktop/temp",
    "userEmail": "user@runbotics.com"
  }
}
```

If at least one action in the process has the process output option enabled, it will be highlighted with the application's primary color and `See output` button will be accessible for finished process instances. The button reveals a modal with selected data based on the data type selected on the configuration page.

<p align="center" width="100%"><img width="830" alt="image" src="https://github.com/runbotics/runbotics/assets/44121335/78102108-9d70-459e-8749-1d00d98048ad"></p>
<p align="center" width="100%"><img width="832" alt="image" src="https://github.com/runbotics/runbotics/assets/44121335/a942530c-49e8-42fa-91d2-5cb8e725b783"></p>
<p align="center" width="100%"><img width="670" alt="image" src="https://github.com/runbotics/runbotics/assets/44121335/274b3488-1acf-401e-b1ec-98dad7dd07ca"></p>


## Process Validation

To save a process it needs to pass all the required validation. Whenever something changes in the modeler's state, validation will be triggered.

**Only saved process can be executed on the bot application!**

The application will make sure that your process passes:

`Connection Error` - has all the elements connected with each other with at least one `flowElement`

`Form Error` - has filled all required fields in each action's form

`Canvas Error` - has only one `start event` at the process beginning

<p align="center" width="100%"><img width="759" alt="image" src="https://github.com/runbotics/runbotics/assets/44121335/a7b08ea2-9140-4f81-ba39-3a1feee414b3"></p>

## Import/Export

Originally `bpmn-js` library generates `.bpmn` files but to enhance user experience our team introduced a new file extension `.rbex` which includes the basic `bpmn` file RunBotics process configuration.
Currently, it contains information about
* bot system
* whether the process requires input data via an attended form
* attended form schema
* whether the process can be triggered by external API or email message

```xml
<runbotics:additionalInfo>
  <runbotics:isTriggerable>
    false
  </runbotics:isTriggerable>
  <runbotics:system>
    {"name":"WINDOWS"}
  </runbotics:system>
  <runbotics:attendedForm>
    <runbotics:isAttended>
      true
    </runbotics:isAttended>
    <runbotics:executionInfo>
      {
        "schema": {
          "type": "object",
          "properties": {
            "input": {
              "title": "Input",
              "type": "string"
            },
            "output": {
              "title": "Output",
              "type": "string"
            }
          },
          "required": [
            "input",
            "output"
          ]
        },
        "uiSchema": {
          "ui:order": [
            "input",
            "output"
          ]
        },
        "formData": {
          "input": "default input value"
        }
      }
    </runbotics:executionInfo>
  </runbotics:attendedForm>
</runbotics:additionalInfo>
```

## Templates

RunBotics application supports creating templates based on available actions and BPMN elements. By nesting objects under fields corresponding to directions on the modeler relative to the parent element, you can create advanced action structures with their form data. [Here](https://github.com/runbotics/runbotics/tree/master/runbotics/runbotics-orchestrator-ui/src/src-app/views/process/ProcessBuildView/Modeler/templates/Template.types.ts) you can explore an in-depth structure of our template notation.

<p align="center" width="100%"><img width="685" alt="image" src="https://github.com/runbotics/runbotics/assets/44121335/918d0ac7-4eaf-453f-91a8-0c0d6020ac84"></p>

```js
{
    label: 'API Template',
    id: 'api.test',
    type: ElementType.SERVICE_TASK,
    bpmnAction: 'api.request',
    output: 'out',
    input: {
        url: 'https://randomuser.me/api/',
        headers: {
            'Content-Type': 'application/json'
        },
        method: 'GET'
    },
    right: {
        type: ElementType.GATEWAY,
        label: 'logicGateway1',
        bottom: {
            expression: '#{out.status == 200}',
            type: ElementType.SERVICE_TASK,
            label: 'assignBodyToVariable',
            bpmnAction: 'variables.assign',
            input: {
                value: '#{out.body}',
                variable: 'body'
            }
        },
        right: {
            type: ElementType.SERVICE_TASK,
            label: 'consoleLogFail',
            bpmnAction: GeneralAction.CONSOLE_LOG,
            input: {
                variables: {
                    status: '#{out.status}'
                }
            },
            default: true
        }
    }
}
```

## Variables
In the RunBotics process you can create variables in a couple of ways:
* define with `Variables` group actions
* define based on the output field of actions like `Run: TypeScript`
* define the process initialization via `attended form` or by starting a child process

Each variable has its name. To use it as e.g. input of another process, type into the input field `#{yourVariableName}`. All available variables will be automatically suggested.

The variable's value will be resolved and substituted just before the start of action execution.

<p align="center" width="100%"><img width="459" alt="image" src="https://github.com/runbotics/runbotics/assets/44121335/483670bd-5e6e-4f2e-804a-b341cb44a63c"></p>

### Legacy
The deprecated way to use variables is `${environment.variables.yourVariableName}` or `${environment.output.yourVariableName}` which will still work but it's not suggested by the app.

## Built-in Functions

RunBotics application provides built-in functions that can modify or generate value based on process variables or fixed value. You can read more about them [here](https://github.com/runbotics/runbotics/wiki/Services). 

## Error Handling
To perform custom action whenever an error is thrown in action during its execution you can use native BPMN `Error Boundary Event`.

To create such an event you need to select `Intermediate Event` from the modeler's side panel. Place it onto the chosen action and change its type to `Error Boundary Event`.
<p align="center" width="100%"><img width="189" alt="image" src="https://github.com/runbotics/runbotics/assets/44121335/8df61518-07da-4f60-8c1c-74e2983af663"></p>

<p align="center" width="100%"><img width="305" alt="image" src="https://github.com/runbotics/runbotics/assets/44121335/e56030d8-a961-4028-88ad-0d2fb6bcaa80"></p>

<p align="center" width="100%"><img width="400" alt="image" src="https://github.com/runbotics/runbotics/assets/44121335/6fc21565-1f84-4047-ae10-7e2b0077a066"></p>

In the following example whenever the browser fails to start process will catch it and redirect the process execution flow to the action that will log error details.

<p align="center" width="100%"><img width="809" alt="image" src="https://github.com/runbotics/runbotics/assets/44121335/c2772782-ea6c-49c7-8ff5-edd80f2f8d46"></p>


## Files Structure
```md
+---Actions  // here we define all internal actions
+---components
+---contexts
+---hooks
|   |   useModelerContext.ts  // allows us to use the modeler inside ProcessBuildView
|   |   useProcessActionVariables.ts  // pulls variables from actions that create variables
|   |   useProcessExport.ts  // exports the rbex file with the process
|   |   useProcessGlobalVariables.ts  // pulls global variables defined in the process
|   |   useProcessImport.ts  // allows us to import rbex files by parsing the xml
|   |   useProcessVariables.ts  // pulls all variables inside the process
|   +---useModelerListener
|           useModelerListener.tsx  // contains all eventBus listeners (validation)
|           useModelerListener.validation.ts  // contains the modeler's validation functions
+---providers
|       ModelerProvider.tsx  // ModelerContext provider
+---store
|   +---slices
|       +---Process  // main source of knowledge about the state of the modeler
+---Templates  // here we define all templates
+---views
|   +---process
|   |   +---ProcessBuildView
|   |   |   +---FloatingGroup
|   |   |   +---Modeler
|   |   |   |   +---ActionFormPanel  // actions' form component
|   |   |   |   |   |   ActionToBPMNElement.ts  // contains functions 
|   |   |   |   |   |   BPMNHelperFunctions.ts  // contains getScope, getParentElement, getRootElement
|   |   |   |   |   +---handlers
|   |   |   |   |   |       CustomLoopHandler.ts  // creates custom loop in modeler
|   |   |   |   |   |       CustomTemplateHandler.ts  // creates templates in modeler (calls mapSchemaToElements)
|   |   |   |   |   +---renderers // render forms - called in ActionFormPanel
|   |   |   |   |   |       ActionFormRenderer.tsx  // renders internal and external actions' form
|   |   |   |   |   |       ConnectionFormRenderer.tsx  // renders flowElements form
|   |   |   |   |   |       JSONSchemaFormRenderer.tsx  // generic renderer used by other renderers
|   |   |   |   |   |       LoopActionRenderer.tsx  // renders loop form
|   |   |   |   |   +---widgets  // used inside action forms (ui:widget)
|   |   |   |   |       +---AutocompleteWidget
|   |   |   |   |       +---BrowserTargetWidget  // handles browser selector election
|   |   |   |   |       +---components
|   |   |   |   |       |       InfoButtonTooltip.tsx  // info icon next to a widget
|   |   |   |   |       +---DraftJSWidget
|   |   |   |   |       +---FieldTemplate
|   |   |   |   |       +---FileDropzone  // uploads files in attended form
|   |   |   |   |       +---IconButton
|   |   |   |   +---ActionListPanel  // side panel with actions
|   |   |   |   |   +---ActionList
|   |   |   |   +---BpmnModeler
|   |   |   |   +---extensions  // modifies modeler behaviour
|   |   |   |   |   +---clipboard
|   |   |   |   |   +---config
|   |   |   |   |   +---contextPad  // actions displayed next to action after focus
|   |   |   |   |   +---customRenderer  // handles action render
|   |   |   |   |   +---elementFactory
|   |   |   |   |   +---modelerPalette  // floating panel with bpmn elements
|   |   |   |   |   +---palette
|   |   |   |   |   +---search  // search action by name (ctrl+f)
|   |   |   |   |   +---types
|   |   |   |   |   +---zoomscroll
|   |   |   |   +---helpers
|   |   |   |   |       elementForm.ts  // functions used by elements' forms
|   |   |   |   |       elementManipulation.ts  // functions that manipulate modeler elements
|   |   |   |   |       elementParameters.ts  // functions for input and output parameters
|   |   |   |   +---templates
|   |   |   |           MapSchemaToElements.ts  // functions responsible for template generation based on schema
|   |   +---ProcessConfigureView
|   +---scheduler
  ```