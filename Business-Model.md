# BusinessObjects

Business objects are entities that describe the information contained in the database. A business object can be either requested individually one a one-time basis or be subscribed to, in which case the subscribed observer will be notified about any changes depending on the type of subscription.
Business Objects can bei either Persistent or Transient. Transient Business Object are created when the applications business logic requires them. Like other objects, they have an id and can be subscribed to in order to be notified about any changes. However, they are never stored in the database and exist only in a specific instance of the backend application

Both transient and persistent business objects emit events when they are stored, which means that any pending changes are stored for other parts of the application to respond to. In the case of persistent business objects, storing means their data is updated on the database as well (or inserted when first created).

## Subscription Types

Business objects can be subscribed to in two ways:

### Subscribe to All Changes

With this subscription, observers will receive a message whenever a any instance of a certain type of business object is stored.

### Subscribe to Instance

With this subscription, the observer will be notified whenever a certain instance (identified by an id) has changes stored.

## Persistent Business Objects

### [[Account]]

### [[User]]

## Transient Business Objects

### [[BOList]]
