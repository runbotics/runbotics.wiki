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

You can find the `processId` in the path on the runbotics process page: `/app/processes/{processId}/{tabName}`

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
<tr><td>variables</td><td>optional</td><td>email</td><td> </td></tr>
<tr><td>callbackUrl</td><td>optional</td><td>string</td><td> </td></tr>
<tr><td>queueCallbackUrl</td><td>optional</td><td>boolean</td><td> </td></tr>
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
  
}
```
</td>
<td>Returned if provided data is invalid.</td>
</tr>

</table>

</details>

#### Notifications

##### Process

Notifications about start and finish of the process will be send on the URL passed as a `callbackUrl` in the process trigger request body.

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


## Configuration
## Scheduling


## Attended form
Attended Form allows you to pass data in the form of input values and files to the process as variables. Depending on the form schema it can be mandatory to pass values to start the process. Form implementation is also used to validate external HTTP requests to start the process, if request's body does not satisfy required data, process won't be started and request will fail.

Attended form can be created at the configuration page of each process. The left side contains a JSON editor for defining fields and widgets, while the right side contains a preview of the form.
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

## Global variables
## Notifications