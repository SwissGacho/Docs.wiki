Currently log messages are sent only to the console (the shell that started the app). The log-level for general messages is set to WARNING by default. This affects any messages issued by imported libraries. The log-level for messages issued by the application code is set to INFO by default.

Log-levels can be changed in 3 ways:
1. In the configuration in the DB
1. In the configuration file.
1. On the commandline

See below when during the application startup changes start to affect logging. The commandline takes precedence over the the configuration file which takes precedence over DB configuration.

The log-level can be set for any logger and will affect also loggers hierarchically below the specified logger. For each package and for each module a logger can be specified according to the import hierarchy. Top level loggers (just below the root) are:
- `moneypilot`
- `asyncio`
- `websockets`
- `aiosqlite`

Log messages received from the frontend use the logger
- `moneypilot.FrontEnd`

Log messages can be configured for package or module specific loggers using the name shown at the left of the log message (after the time); for instance `moneypilot.database.dbms` or `moneypilot.database.dbms.sqlite`. **Loggernames are case sensitive.**

Known log-levels are: `DEBUG`, `INFO`, `WARNING`, `ERROR` and `CRITICAL`. Log-levels are not case sensitive.

To completely silence a logger, use `OFF`, `DISABLE`, or `DISABLED` as the level. This removes all output from that logger regardless of the root level.

## Setting the Log-Level of Loggers
Logging is configured as a nested dictionary in the configuration and is located under the top level key `logging`. The log configuration is a nested dictionary with the following special keys:
- `default`: Specify the log-level of the root logger (including imported libraries).
- `level`: Specify the log-level of the parent logger. This is useful if the parent logger is configured using a dictionary if you want to configure its sub-loggers.

Any other key is interpreted as the name of a logger. The value for a logger key is either a log-level or a dictionary of configurations for sub-loggers. Loggers can be specified either using the dot notation or nested dictionaries. 

### Set Log-Level in Configuration
Reading the configuration from the DB happens late during the application start. Only after the DB connection is set up and the configuration has been read the log configuration takes effect. The full configuration in the DB might look like:
```json
{
  "app": {
      "userMode": "single"
  },
  "logging": {
    "default": "warning",
    "moneypilot": {
      "level": "info",
      "database": {
        "dbms": {
          "level": "info",
          "sqlite": "debug"
        }
      }
    }
  }
}
```


### Set Log-Level in Configuration File
The configuration file is primarily used to configure the database access. By nature the configuration file is interpreted earlier then reading the configuration from DB. If log messages while connecting to the DB should be displayed, the log configuration can be included in this file. The configuration file might look like:
```json
{
  "db_cfg": {
    "file": "money_pilot.sqlite.db"
  },
  "logging": {
    "default": "error",
    "moneypilot": {
      "level": "info",
      "database": {
        "dbms": {
          "level": "info",
          "sqlite": "debug"
        }
      }
    }
  }
}
```

The format and semantics of the `logging` section are identical to the configuration in the DB.

### Set Log-Level on the Commandline
Log-level configuration can be passed directly on the commandline using the notation `key[.key]*=value`. The key path mirrors the nesting of the configuration dictionary. Each dot-separated segment corresponds to one level of nesting.

Examples:
```bash
python money_pilot.py logging.default=debug
python money_pilot.py logging.moneypilot=debug
python money_pilot.py logging.moneypilot.database.dbms=info
python money_pilot.py logging.moneypilot.database.dbms.sqlite=debug
```

Multiple configuration items can be combined on one commandline:
```bash
python money_pilot.py logging.moneypilot.database.dbms.level=debug logging.moneypilot.database.dbms.db_base=off
```

Commandline arguments take effect immediately when the application starts, before any configuration file or database configuration is read. They are the earliest source of log configuration and they take precedence over the configuration file and the DB configuration.

### Usage of the `level` Key
Basically the following configurations both set the level of logger `moneypilot.database.dbms` to `INFO`:
```json
{"logging": {"moneypilot": {"database": {"dbms": "info"}}}}
{"logging": {"moneypilot": {"database": {"dbms": {"level": "info"}}}}}
```
However the first does not allow to set the logger `moneypilot.database.dbms.sqlite`. If you want to set it to `DEBUG` only one of the following works:
```json
{"logging": {"moneypilot": {"database": {"dbms": {"level": "info", "sqlite": "DEBUG"}}}}}
{"logging": {"moneypilot": {"database": {"dbms": {"level": "info", "sqlite": {"level": "DEBUG"}}}}}}
```

This is important, when a configuration takes precedence over another. For instance when the DB configuration is:
```json
{"logging": {"moneypilot": {"database": {"dbms": {"sqlite": "DEBUG"}}}}}
```
and you specify on the commandline:
```bash
python money_pilot.py logging.moneypilot.database.dbms=info
```
the `INFO` level overrides the `sqlite` configuration and all loggers below `moneypilot.database.dbms` are set to `INFO`. If you want to keep the level of a sub-logger you can use the commandline:
```bash
python money_pilot.py logging.moneypilot.database.dbms.level=info
```
