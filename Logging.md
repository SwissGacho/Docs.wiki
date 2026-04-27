Currently log messages are sent only to the console (the shell that started the app). The log-level for general messages is set to WARNING by default. This affects any messages issued by imported libraries. The log-level for messages issued by the application code is set to INFO by default.

Log-levels can be changed in 3 ways:
1. In the configuration in the DB
1. In the configuration file.
1. On the commandline

See below when during the application startup changes start to affect logging.

The log-level can be set for any logger and will affect also loggers hierarchically below the specified logger. For each package and for each module a logger can be specified according to the import hierarchy. Top level loggers (just below the root) are:
- `moneypilot`
- `asyncio`
- `websockets`
- `aiosqlite`

Log messages received from the frontend use the logger
- `moneypilot.FrontEnd`

Log messages can be configured for package or module specific loggers using the name shown at the left of the log message (after the time); for instance `moneypilot.database.dbms` or `moneypilot.database.dbms.sqlite`. **Loggernames are case sensitive.**

Known log-levels are: `DEBUG`, `INFO`, `WARNING`, `ERROR` and `CRITICAL`. Log-levels are not case sensitive.

## Setting the Log-Level of Loggers
Logging is configured as a nested dictionary in the configuration and is located under the top level key `logging`. The log configuration is a nested dictionary with the following special keys:
- `default`: Specify the log-level of the parent logger. If this key is used under the main key (`logging`), this will configure the root logger (including imported libraries).

Any other key is interpreted as the name of a logger. The value for a logger key is either a log-level or a dictionary of configurations for sub-loggers. Loggers can be specified either using the dot notation or nested dictionaries. The following configurations are equivalent:

```json
{"logging": {"moneypilot": "warning", "moneypilot.database": {"dbms": "info", "dbms.sqlite": "debug"}}}
```

```json
{"logging": {"moneypilot": "warning", "moneypilot.database.dbms": "info", "moneypilot.database.dbms.sqlite": "debug"}}
```

### Set Log-Level in Configuration
Reading the configuration from the DB happens late during the application start. Only after the DB connection is set up and the configuration has been read the log configuration takes effect. The full configuration in the DB might look like:
```json
{
  "app": {
      "userMode": "single"
  },
  "logging": {
    "moneypilot": "warning",
    "moneypilot.database": {
      "dbms": "info",
      "dbms.sqlite": "debug"
    }
  }
}
```


### Set Log-Level in Configuration File
The configuration file is primarily used to configure the database access. By nature the configuration file is interpreted earlier then reading the configuration from DB. If log messages while connecting to the DB should be displayed, the log configuration can be included in this file. The configuration file might look like:
```json
{
    "db_cfg": {"db": "SQLite", "file": "C:\\ProgramData\\moneypilot\\money_pilot.sqlite.db"},
    "logging": {
        "moneypilot": "info", 
        "moneypilot.database.dbms": "info", 
        "moneypilot.database.dbms.sqlite": "debug"
    }
}
```