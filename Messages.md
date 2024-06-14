Messages exchanged between frontend and backend are formatted in JSON. Each message has the following attributes.
Attribute | Description
--- | ---
"type" | Type (purpose) of the message (See deswcriptions below)
"token" | Connection token associated with current WebSocket connection
"status" | Optional status code. This attribute is set only when the sender is in a status that needs some action by the receiver.

### [[Admin Messages]]

### [[Data Messages]]