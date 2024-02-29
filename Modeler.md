# Overview

### Modeler 

Modeler is a canvas on which we build processes. Implementation is based the `bpmn-js` library with our modifications. It can be found on the process build page. 

### Element/Shape

Due to the inconsistency of the modeler, we use these terms interchangeably. Shape is a single standalone element inside the modeler. Shape consists of a couple of elements including `businessObject`, element coordinates, element call reference, etc. An action connection is also an element.

### Action

An action is defined by RunBotics. It consists of
* unique id
* script (e.g. general.delay)
* action form
* action runner

Actions are defined inside `runbotics-orchestrator-ui/src/src-app/Actions` and using external actions.

### External Action

An external action is a type of an action that is not defined at `desktop` application. Source code is imported at `desktop` start up stage in the form of nodejs libraries. Graphical representation used in modeler's actions list is created at `Actions` page via [react-jsonschema-form](https://www.npmjs.com/package/@rjsf/core) package. All details on `Actions` page must match those defined in action's source code.

### EventBus

EventBus is an object that emits and gives you the opportunity to subscribe to specific events inside the modeler. Example:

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
* actionId - runbotics action identifier
* validationError - boolean, based on this block is coloured
* ExtensionElements - see [here](#ExtensionElements)
* implementation - this is where the action is executed

### ExtensionElements

ExtensionElements store, among other things, `inputParameters` and `outputParameters`

### Parameters
`inputParameters` and `outputParameters` are part of the extension elements that store the data of the completed action form. It is based on them we generate xml and validate the forms example.

```xml
<camunda:inputOutput>
  <camunda:inputParameter name="variable">car</camunda:inputParameter>
  <camunda:inputParameter name="value">1</camunda:inputParameter>
  <camunda:inputParameter name="script">variables.assign</camunda:inputParameter>
</camunda:inputOutput>
```



# Files structure
```md
+---Actions  // here we define all internal actions
+---components
+---contexts
+---hooks
|   |   useModelerContext.ts  // allows us to use the modeler inside ProceessBuildView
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
|   |   |   |           MapSchemaToElements.ts  // functions responsible for templates generation based on schema
|   |   +---ProcessConfigureView
|   +---scheduler
  ```