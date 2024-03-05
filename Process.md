## Execution
### API
#### Token

To be able to run a process in RunBotics through the API, you first need to obtain a token. For this, use the following endpoint.

<details>
 <summary>
  <code>POST</code>
  <strong>
    <code>/api/authenticate</code>
  </strong>
 </summary>

##### Query Parameters

<table>
<tr><td>name</td> <td>type</td> <td>data type</td></tr>
<tr><td>username</td><td>required</td><td>email</td></tr>
<tr><td>password</td><td>required</td><td>string</td></tr>
<tr><td>rememberMe</td><td>optional</td><td>boolean</td></tr>
</table>

##### Responses

<table>
<tr><td> http code </td> <td> content-type </td> <td>response</td> <td>description</td></tr>
<tr>
<td>200</td>
<td>

`application/json`
</td>
<td>

```json
{
  "id_token": "<string>"
}
```
</td>
<td>Returned if the request is successful.</td>
</tr>

<tr>
<td>401</td>
<td>

`application/json`
</td>
<td>

```json
{
  "type": "https://runbotics.com/problem/problem-with-message",
  "title": "Unauthorized",
  "status": 401,
  "detail": "Incorrect credentials",
  "path": "/api/authenticate",
  "message": "error.http.401"
}
```
</td>
<td>Returned if provided data is invalid.</td>
</tr>

</table>
</details>

#### Process Start

You can find the `processId` in the path on the RunBotics process page: `/app/processes/{processId}/{tabName}`

<details>
 <summary>
  <code>POST</code>
  <strong>
    <code>/scheduler/trigger/{processId}</code>
  </strong>
 </summary>

##### Path Parameters

<table>
<tr><td>name</td> <td>type</td> <td>data type</td></tr>
<tr><td>processId</td><td>required</td><td>bigint</td></tr>
</table>

##### Query Parameters

<table>
<tr><td>name</td> <td>type</td> <td>data type</td><td>description</td></tr>
<tr><td>variables</td><td>optional</td><td>object</td><td>

object of variables the process will be executed with. If `attended form` was defined and enabled, the application will validate it based on required fields of the form
</td></tr>
<tr><td>callbackUrl</td><td>optional</td><td>string</td><td>address to which request will be sent when the process update has occurred</td></tr>
<tr><td>queueCallbackUrl</td><td>optional</td><td>string</td><td>address to which request will be sent when the queue update has occurred</td></tr>
<tr><td>timeout</td><td>optional</td><td>integer</td><td>time in milliseconds after process execution request will be removed from the queue when didn't reach bot searching phase</td></tr>
</table>

##### Responses

<table>
<tr><td> http code </td> <td> content-type </td> <td>response</td> <td>description</td></tr>
<tr>
<td>200</td>
<td>

`application/json`
</td>
<td>

```json
{
  "queueProcessId": "<string>"
}
```
</td>
<td>Returned if the request is successful</td>
</tr>

<tr>
<td>400</td>
<td>

`application/json`
</td>
<td>

```json
{
  "message": "You haven't provided variables for attended process: input",
  "statusCode": 400
}
```
</td>
<td>Returned if provided data is invalid</td>
</tr>

<tr>
<td>401</td>
<td>

`application/json`
</td>
<td>

```json
{
  "statusCode": 401,
  "message": "No auth token",
  "error": "Unauthorized"
}
```
</td>
<td>Returned if a token was not provided or has expired</td>
</tr>

<tr>
<td>403</td>
<td>

`application/json`
</td>
<td>

```json
{
  "message": "Process \"1001\" is not triggerable",
  "statusCode": 403
}
```
</td>
<td>Returned if the requester does not have access to trigger the process or the trigger feature has not been enabled</td>
</tr>

<tr>
<td>404</td>
<td>

`application/json`
</td>
<td>

```json
{
  "message": "Process (1234) does not exist",
  "statusCode": 404
}
```
</td>
<td>Returned if process does not exist</td>
</tr>

</table>

</details>

#### Notifications

By sending a request of process execution the requester can be notified about the updates related to the given process execution request. Notifications were split into queue and process-related.

Notification requests are sent to valid `callbackUrl` and `queueCallbackUrl` provided in the request body. If those optional properties are not provided, they will be ignored by the app.

##### Process

RunBotics will notify the requester when:

* process has started
* process could not be started due to lack of bots 
* process execution failed
* process has been terminated manually
* process completed

Notifications will be sent on the URL passed as a `callbackUrl` in the process trigger request body.


<details><summary>Query Parameters</summary>
<table>
<tr><td>name</td> <td>type</td> <td>data type</td><td>description</td></tr>
<tr><td>status</td><td>required</td><td>'IN_PROGRESS' | 'COMPLETED' | 'ERRORED' | 'TERMINATED'</td><td>status of the process execution</td></tr>
<tr><td>started</td><td>required</td><td>ISO 8601 string</td><td>process start time</td></tr>
<tr><td>finished</td><td>required</td><td>ISO 8601 string</td><td>process finish time</td></tr>
<tr><td>processId</td><td>required</td><td>bigint</td><td>executed process id</td></tr>
<tr><td>input</td><td>required</td><td>object</td><td>process input</td></tr>
<tr><td>output</td><td>optional</td><td>object</td><td>process execution output</td></tr>
<tr><td>processInstanceId</td><td>optional</td><td>UUID</td><td>id of the process execution instance</td></tr>
<tr><td>error</td><td>optional</td><td>string</td><td>error message</td></tr>
</table>
</details>

##### Queue

RunBotics will notify the requester when:

* change of the process position in the queue
* deletion of the process from the queue
* process became the first process in the queue and the application started to search for a bot to execute it
* timeout has been reached and the process was removed from the queue

Notifications will be sent on the URL passed as a `queueCallbackUrl` in the process trigger request body.

<details><summary>Query Parameters</summary>
<table>
<tr><td>name</td> <td>type</td> <td>data type</td><td>description</td></tr>
<tr><td>type</td><td>required</td><td>'UPDATE' | 'ACTIVE' | 'REMOVE' | 'TIMEOUT'</td><td>type of queue update</td></tr>
<tr><td>initialDate</td><td>required</td><td>ISO 8601 string</td><td>time when the process was added to the queue</td></tr>
<tr><td>updateDate</td><td>required</td><td>ISO 8601 string</td><td>time of the update</td></tr>
<tr><td>processQueueId</td><td>required</td><td>string</td><td>id of the process in the queue</td></tr>
<tr><td>input</td><td>required</td><td>object</td><td>process input provided with start request</td></tr>
<tr><td>processId</td><td>required</td><td>UUID</td><td>id of the process to execute</td></tr>
<tr><td>queuePosition</td><td>optional</td><td>integer</td><td>current position of the process in the queue</td></tr>
</table>
</details>

### Email

RunBotics processes can be triggered by an email message. This feature relies on Microsoft Outlook mailbox and it's webhook API.

#### Prerequisites
1. Make sure that you have created application's registry on Azure
2. Provide required environment variables
`MS_TENANT_ID`, `MS_CLIENT_ID`, `MS_CLIENT_SECRET`, `MS_USERNAME`, `MS_PASSWORD`
3. Make sure that endpoints `/scheduler/notifications/email` and `/scheduler/notifications/email/lifecycle` can be accessed by an external API

#### Process Configuration
Due to lack of email message validation, only public processes are allowed to be triggered by email.
1. Change process access to public
2. Enable trigger option at configuration page
3. Optionally, configure attended form - email message will be validated with it

#### Email Message
1. Recipient's address should match email defined at Azure registry
2. Subject should contain only process id number
3. Email body is a place for process input variables. You can provide them in the form of JSON object or by more simple notation:

```
variable1 = example value of variable1
variable2 = another variable
variable3 = 2137
```
**Every variable should be defined in a single line**

4. Attachments' names should reflect process variables' names 

## Configuration

Every RunBotics process allows to configure:
* [bot system](https://github.com/runbotics/runbotics/wiki/Bot#system)
* [bot collection](https://github.com/runbotics/runbotics/wiki/Bot#collection)
* type of [process output](https://github.com/runbotics/runbotics/wiki/Modeler#process-output)
* [attended form](#attended-form)
* triggability
* [notification](#notification)

Discover the pinned links for further reading.

<p align="center" width="100%"><img width="340" alt="image" src="https://github.com/runbotics/runbotics/assets/44121335/e4a944ec-c0d5-4dd4-b37a-385c37f95c6f"></p>

### Process Trigger

RunBotics processes are **not** triggerable by external APIs by default. To start process via http request first switch related option at the configuration page, otherwise, requests will be ignored.

## Attended Form
Attended Form allows you to pass data in the form of input values and files to the process as variables. Depending on the form schema it can be mandatory to pass values to start the process. Form implementation is also used to validate external HTTP requests to start the process, if the request's body does not satisfy the required data, the process won't be started and the request will fail.

The attended form can be created on the configuration page of each process. The left side contains a JSON editor for defining fields and widgets, while the right side contains a preview of the form.
The form uses `react-jsonschema-form` library to map its description into `Material UI` components. In the editor you can distinguish three sections:
* `schema` definition of fields and variable types
* `uiSchema` parameterization of fields
* `formData` default values for input fields

More information can be found here:
* [Playground](https://rjsf-team.github.io/react-jsonschema-form)
* [Documentation](https://rjsf-team.github.io/react-jsonschema-form/docs)

### Widgets
The form supports widgets for quickly implementing an action, such as. 
* `FileDropzoneWidget` renders a file-picker that allows uploading a file (e.g. xlsx). It will be accessible in a process as a path to the file on the cloud and can be downloaded on the bot with `Cloud File: Download` (OneDrive platform)
* `DatePickerWidget` renders a date input field

## Scheduling

RunBotics processes can be run automatically on a given day and time. At each process page on the `RUN` page user can create multiple schedules specifying time and frequency.

<p align="center" width="100%"><img width="1304" alt="schedule" src="https://github.com/runbotics/runbotics/assets/44121335/3c96e623-43fe-4101-b9ce-9fba039c82c0"></p>

**When [attended form](#attended-form) is defined and enabled user will be asked to fill the attendance form with data for every scheduled process execution.**

## Global variables

Global variables are variables that can be shared between processes. At the `Global variables` page user can define multiple global variables in the form of string, boolean and list of strings.

<p align="center" width="100%"><img width="948" alt="global" src="https://github.com/runbotics/runbotics/assets/44121335/ef989dc9-21f3-4dd3-8a82-7a7cf1767d4d"></p>

To use a global variable in the process simply add the `Variables: Assign global` action and choose the variable you want. Single action allows you to place multiple global variables at once. In the next actions, global variables will be accessible under their original name. Users can modify or rename the variable but it only is going to affect the current variable's instance value.

**Processes cannot mutate the value of a global variable which could affect other processes**

## Notification

Users can be notified by the application about process execution failure. Every subscriber will receive an email message about process failure with a link to the exact execution in the history. The notification option is available on the process configuration page.

<p align="center" width="100%"><img width="379" alt="image" src="https://github.com/runbotics/runbotics/assets/44121335/b28adda5-abec-4990-932a-4b875f4bb5f1"></p>
