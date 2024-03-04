## Overview
### Collection

RunBotics divides bots into collections. It allows to:
* limit the pool of bots in which application will look for bot to execute the process
* hide bots from unprivileged users

Every bot in order to be connected to the application need to have configured collection identifier `RUNBOTICS_BOT_COLLECTION` which will be validated at the connection attempt.

Creation and bots' collections management is available on **Bots > Collections**.

### System

The process of bot searching for RunBotics process execution consists also of bot system property. Bot's system is automatically detected at application start phase and passed to `scheduler` at connection attempt. Defined in process configuration system limits pool of bots in the collection.

## Important Logic
## Creating New Action
## External Actions
## Building Your Bot