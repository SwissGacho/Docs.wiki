Currently log messages are sent only to the console (the shell that started the app). The log level for general messages is set to WARNING by default. This affects any messages issued by imported libraries. The log level for messages issued by the application code is set to INFO by default.

Log levels can be changed in 3 ways:
1. In the configuration in the DB
1. In the configuration file.
1. On the commandline

The log level can be set for any logger and will affect also loggers hierarchically below the specified logger. For each package and for each module a logger can be specified according to the import hierarchy. Top level loggers (just below the root) are:
- `moneypilot`
- `asyncio`
- `websockets`
- `aiosqlite`

Log messages received from the frontend use the logger
- `moneypilot.FrontEnd`

Log messages can be configured for package or module specific loggers using the name shown at the left of the log message (after the time); for instance `moneypilot.database.dbms` or `moneypilot.database.dbms.sqlite`. **Loggernames are case sensitive.**

Known log levels are: `DEBUG`, `INFO`, `WARNING`, `ERROR` and `CRITICAL`. Log levels are not case sensitive.