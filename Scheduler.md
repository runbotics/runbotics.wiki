## Overview

## Queue

Process execution flow is automated. User does not need to specify every time on which bot process should be executed. RunBotics introduced bot collection feature to ease bot searching stage (more info [here](https://github.com/runbotics/runbotics/wiki/Bot#collection)). By default every new process is executed on bot in `Public` collection (bots provided by RunBotics) without operation system limitation. User can change default setting any time on process' [configuration](https://github.com/runbotics/runbotics/wiki/Process#configuration) page.

To enable automated bot searching stage, [bull](https://www.npmjs.com/package/bull) job queue was introduced. Currently, every process execution request is queued on `scheduler` service and handled one by one making sure no bot will perform more than 1 process at the time.

Before the process execution request is run on the bot, the following steps must be performed:

1. Validation of process access
2. Validation of attended process required variables 
3. Create job in the queue
    1. Send notification to the requester about the place in the queue
    2. Send a response with job details
4. Look for bot based on process configuration
    1.  If there is no bot to handle the process or job waits more than a minute for a bot then stop searching and notify requester about failure
5. Upload files to the temporary folder on OneDrive
6. Send process execution message to the bot
7. Update bot status in the database
8. Send notification to the requester about start of the process
9. Release the queue

## Microsoft Integration

Scheduler service has been integrated with Microsoft Graph API to:

1. Subscribe for incoming emails to the Outlook inbox and run processes based on them
2. Upload files and manage them on the OneDrive repository

Microsoft provides javascript libraries to ease the integration:

`@azure/msal-node` was used for authentication 

`@microsoft/microsoft-graph-client` was used to perform every request to the Microsoft servers

## Websocket Messages

To handle websocket communication between scheduler and bots or clients apps `socket.io` library was used. 

### Bot

Scheduler app is responsible for starting/terminating processes and handling every update related to the process, action and loop sent from connected bots.

### UI

Scheduler app notifies clients about change of bots statuses, updates about the process stages before it is ran on bot and sends to specific clients messages containing updates of the running process.