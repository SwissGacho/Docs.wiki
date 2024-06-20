Data messages are used by the Frontend to access data objects or a list of such objects from the database, to store changed data to the database and by the Backend to send requested data to the Frontend and to notify the Frontend when data delivered earlier has been changed by another Frontend instance.

## Fetch Message

An identified [Business Object](https://github.com/SwissGacho/Docs/wiki/Business-Model#account) is requested by this message. 
Attribute |  Example | Description
--- | --- | ---
"type" | "Fetch" | 
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" | 
"status" | None | Optional status. Usually omitted.
"object" | "account" | Type of the object requested.
"index" | 51 | Value identifying the object (attribute data type depends on the object type)

## Object Message

The server sends a requested [Business Object](https://github.com/SwissGacho/Docs/wiki/Business-Model#account) with this message to the Frontend.
The delivered payload depends on the object type.
Attribute |  Example | Description
--- | --- | ---
"type" | "Object" | 
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" | 
"status" | None | Optional status. Usually omitted.
"object" | "user" | Requested object type .
"index" | 5 | Identifier of the requested object.
"payload" | {"id": 5, "username": "Mike", "name": "Michael Underwriter"} | JSON formatted content of the object. See [[Business Model]] for the structure.

## Store Message

The Frontend sends a [Business Object](https://github.com/SwissGacho/Docs/wiki/Business-Model#account) with this message to the server when a change of the object content or a new object should be stored in the DB.
The payload depends on the object type.
Attribute |  Example | Description
--- | --- | ---
"type" | "Store" | 
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" | 
"status" | None | Optional status. Usually omitted.
"object" | "user" | Requested object type .
"index" | 5 | Identifier of the changed object. `''` (empty string) for a new object.
"payload" | {"id": 5, "username": "Mike", "name": "Michael the Great"} | JSON formatted content of the object. See [[Business Model]] for the structure.