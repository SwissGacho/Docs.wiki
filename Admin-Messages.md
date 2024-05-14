## Hello Message

After establishing a WebSocket connection the server sends a message providing the token to be used for this session.
Attribute |  Example | Description
--- | --- | ---
"type" | "Hello" | 
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" | This token should be used in all following messages in both directions
"status" | "No DB" | Optional status set to "No DB" if the backend has no access to a DB and the frontend is required to provide the DB configuration.


## Login Message

This must be the first message of the client providing login credentials or a valid token from a previous connection. The "prev_token" becomes invalid.
Attribute | Optional |  Example | Description
--- | --- | --- | ---
"type" | No | "Login" |
"token" | No | "8wehrg3w4uzse97rrhgf5hz8aewehf98" |
"name" | Yes | "LoginComponent" | Name of the connection usually derived from the owning frontend component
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

## SetupMessage

Setup configuration for the DB and user mode.
Attribute |  Example | Description
--- | --- | ---
"type" | "setup" |
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" |
"user_mode" | "single" | User mode: either `single` or `multi`