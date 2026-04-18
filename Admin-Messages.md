## Hello Message

After establishing a WebSocket connection the server sends a message providing the token to be used for this session.
Attribute |  Example | Description
--- | --- | ---
"type" | "Hello" | 
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" | This token should be used in all following messages in both directions
"status" | "NoDB" | Optional status set to `NoDB` if the backend has no access to a DB and the frontend is required to provide the DB configuration.

## Login Message

This must be the first message of the client providing login credentials or a valid token from a previous connection. The "prev_token" becomes invalid.
Attribute | Optional |  Example | Description
--- | --- | --- | ---
"type" | No | "Login" |
"token" | No | "8wehrg3w4uzse97rrhgf5hz8aewehf98" |
"component" | Yes | "LoginComponent" | Name of the connection usually derived from the owning frontend component
"user" | Yes | "mike" | Username, mandatory if no session or previous token provided
"ses_token" | Yes | "7898ihoefb78t6987fhzveoiezt" | Valid session token
"prev_token" | Yes | "bg6t67vbiuouzr678bou" | Valid token from a previous connection
"is_primary" | Yes | true | Whether this connection should be the primary connection. If the backend already knows a primary connection, the new connection replaces the old

## Welcome Message

The server sends this message as a response for the login message if the login is accepted. 
Attribute |  Example | Description
--- | --- | ---
"type" | "Welcome" |
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" | 
"ses_token" | "7898ihoefb78t6987fhzveoiezt" | Session token
"version_info" | {"version": "1.0.0"} | Optional. Version information of the application. Only sent on the primary connection.

## Bye Message

If the login request is not accepted for any reason, the server sends this message.
Attribute |  Example | Description
--- | --- | ---
"type" | "Bye" |
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" |
"reason" | "Access denied" | Reason for not granting access

## Log Message

Request the server to log a message.
Attribute |  Example | Description
--- | --- | ---
"type" | "Log" |
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" |
"log_level" | "info" | Severity of log message. Any value from: debug, info, warning, error, critical
"message" | "Something peculiar has happened" | Message text to be logged
"caller" | "ConnectionService.handleHandshakeMessages" | Optional information of the calling method.

## FetchSetup Message

The frontend sends this message during the setup procedure to request the current configuration state from the backend.
Attribute |  Example | Description
--- | --- | ---
"type" | "FetchSetup" |
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" |
"object" | "setup_config" | Type of the requested setup object. Currently always `setup_config`.
"index" | "" | Optional identifier of the requested object.

## ObjectSetup Message

The backend sends this message in response to a `FetchSetup` message, providing the current configuration state for the setup dialogue.
Attribute |  Example | Description
--- | --- | ---
"type" | "ObjectSetup" |
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" |
"object" | "setup_config" | Type of the returned setup object.
"index" | "" | Identifier of the returned object.
"payload" | [see 'Setup Payload' below](https://github.com/SwissGacho/Docs/wiki/Admin-Messages#setup-payload) | Object describing the current configuration state.

#### Setup Payload
Attribute |  Example | Description
--- | --- | ---
"system" | {"os": "Linux"} | System information from the application configuration.
"search_path" | ["/etc/moneypilot", "/home/user"] | List of paths searched for the DB configuration file.
"db_paths" | ["/var/lib/moneypilot"] | List of paths where DB files are located.

## StoreSetup Message

The frontend sends this message during the setup procedure to store the configuration provided by the user.
Attribute |  Example | Description
--- | --- | ---
"type" | "StoreSetup" |
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" |
"payload" | [see 'Store Setup Payload' below](https://github.com/SwissGacho/Docs/wiki/Admin-Messages#store-setup-payload) | Object containing the new configuration to be stored.

#### Store Setup Payload
Attribute |  Example | Description
--- | --- | ---
"configuration" | [see 'Configuration' below](https://github.com/SwissGacho/Docs/wiki/Admin-Messages#configuration) | Object describing DB configuration and user mode
"dbcfg_file" | "configuration.json" | Relative or absolute file path for the DB configuration file (see [Determine the Database](https://github.com/SwissGacho/Docs/wiki/Setup-Configuration#determine-the-database))
"adminuser" | [see 'Admin User' below](https://github.com/SwissGacho/Docs/wiki/Admin-Messages#admin-user) | Object, mandatory for user mode `multi`, ignored for user mode `single`

#### Configuration
Attribute |  Example | Description
--- | --- | ---
"app" | {"userMode":"single"} | App configuration with user mode: either `single` or `multi`
"db_cfg" | see below | Object containing DB configuration, see below either [SQLite DB Config](https://github.com/SwissGacho/Docs/wiki/Admin-Messages#sqlite-db-config) or [MySQL/MariaDB DB Config](https://github.com/SwissGacho/Docs/wiki/Admin-Messages#mysqlmariadb-db-config)

#### SQLite DB Config
Attribute |  Example | Description
--- | --- | ---
"db" | "SQLite" | always "SQLite"
"file" | "money_pilot.sqlite.db" | Absolute path to DB file.

#### MySQL/MariaDB DB Config
Attribute |  Example | Description
--- | --- | ---
"db" | "MariaDB" | always "MariaDB"
"host" | "localhost" | Hostname or IP address of DB server.
"db" | "mp" | Database name (schema name) to be used.
"dbuser" | "mp" | Application user name to login to the DB.
"password" | "WhoKnows" | Password for 'dbuser'.

#### Admin User
Attribute |  Example | Description
--- | --- | ---
"name" | "Max" | Login name for the initial user with admin rights
"password" | "HardToGuess?" | Initial password for the admin user.

## Echo Message

The `EchoMessage` should only be used for testing purposes.
The frontend as well as the backend should send the contained payload on the specified connection.
Attribute |  Example | Description
--- | --- | ---
"type" | "Echo" |
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" |
"component" | "AppComponent_1" | `component` attribute given in the `LoginMessage` of the connection the echo is requested for.
"payload" | "{ill formatted message}" | Content to be sent on the requested connection. This would be usually a random message or any arbitrary text.