ChordataWeb Apps can access a simple PubSub mechanism to publish events and define handlers for subscribed events. This is often called the Observer pattern.

# Recieving messages

Apps can contain an optional `observers.json` file that defines messages to subscribe to. This is structured similarly to the `routes.json` file, except that the keys are the message being subscribed to rather than a route. The 'package' and 'function' properties define the handler for the subscription. The handler can return data of any type, which will be returned to the sender.

## Message handlers

The function defined to handle a message is passed an instance of `chordataweb.events:EventParams`

The `EventParams` object provides methods to get essential values and utilities:

`get_database()` Get the current database object.

`get_configuration()` Get the global configuration dictionary.

`get_payload()` Get the message payload, it can be any data type.

`get_from()` Returns the App name of the message sender.

`get_event_manager()` Get the event system object so that a handler can send messages if necessary.

# Sending messages

In a Rout handler, the Event messaging system can be retrieved by calling `ServerEnvironment:get_event_manager()`. The `EventManager` has a method `send("name", payload)` to broadcast a message. The first parameter is the name of the event message, and the second is an arbitrary value as the payload; it can be any type. The `send()` method returns a dictionary of values returned from the matching handlers, the keys in the dictionary are the names of the Apps that responded.