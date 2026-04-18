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

## FetchList Message

A list of [Business Objects](https://github.com/SwissGacho/Docs/wiki/Business-Model#account) is requested by this message
Attribute |  Example | Description
--- | --- | ---
"type" | "FetchList" | 
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" | 
"status" | None | Optional status. Usually omitted.
"object" | "user" | The type of BusinessObject of which a list is requested.
"conditions" | {"role": "admin"} | Optional filter conditions to restrict the returned list.

## FetchNavigationHeaders Message

This message requests a list of the possible relationships a type of [Business Objects](https://github.com/SwissGacho/Docs/wiki/Business-Model#account) can have. The headers are returned with a NavigationHeaders Message.
Attribute |  Example | Description
--- | --- | ---
"type" | "FetchNavigationHeaders" | 
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" | 
"status" | None | Optional status. Usually omitted.
"object" | "user" | The type of object for which relations are being requested. If this is not filled, navigation headers for the tree root will be returned.
"parentIndex" | 156 | ID of the object for which navigation headers are being requested.

## FetchSchema Message

This message requests the attribute schema of a [Business Object](https://github.com/SwissGacho/Docs/wiki/Business-Model#account) type. The schema is returned with an ObjectSchema Message.
Attribute |  Example | Description
--- | --- | ---
"type" | "FetchSchema" | 
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" | 
"status" | None | Optional status. Usually omitted.
"object" | "user" | The type of BusinessObject whose schema is requested.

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

## ObjectList Message

An outgoing message that contains identifying information for an object list. The list is a transient business object with filter criteria to provide a list of all [Business Objects] in the database of a certain type that match the criteria.
Attribute |  Example | Description
--- | --- | ---
"type" | "ObjectList" | 
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" | 
"status" | None | Optional status. Usually omitted.
"index" | 12 | ID of the transient business object that describes the list. Can be used to unsubscribe from the list
"payload" | {"objects": [12, 16, 20]} | List of ids of the objects that match the criteria

## NavigationHeaders Message

Contains a list of navigation headers that describe relations of a particular [Business Object] to other business objects.
Attribute |  Example | Description
--- | --- | ---
"type" | "NavigationHeaders" | 
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" | 
"status" | None | Optional status. Usually omitted.
"payload" | {"headers": ["user", "account"]} | An object providing a list of strings, which are the navigation headers.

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

## ObjectSchema Message

A message containing a specification for a business object. It contains the attributes of the object and their types in a JSON format.

Attribute |  Example | Description
--- | --- | ---
"type" | "ObjectSchema" | 
"token" | "8wehrg3w4uzse97rrhgf5hz8aewehf98" | 
"status" | None | Optional status. Usually omitted.
"object" | "user" | Requested object type.
"payload" | {"username": {"type": "str", "flags": {}, "access_level": "read_write"}} | JSON object mapping each attribute name to its schema descriptor. Each descriptor contains: `type` (one of: int, float, str, date, datetime, dict, flag, relation), `flags` (optional constraints, e.g. enum values or relation target type), and `access_level` (one of: read_only, read_write, write_only).
