ChordataWeb provides a facility to cleanly abstract Models and Controllers. This keeps the application logic in cleanly defined classes that are decoupled from the specifics of the server environment and specific implementation of the Models. With this level of abstraction, testing and verifying the business logic is much easier.

## Model abstraction

Models are implemented by extending `chordataweb.interfaces.model:BaseModel`. This base class provides a constructor that accepts an instance of the `Database`, derived from `BaseDatabase`, and the configuration dictionary. Both are optional, and in some cases, the database or configuration would be unused. Also, within the Controllers, there are circumstances where a non-functional inert instance of a Model is valid.

The constructor sets standard properties on the instance. `self.database` is the database object, a database controller derived from BaseDatabase. `self.connection` is an active connection to the current database, ready to perform queries against. `self.configuration` is the dictionary of configuration values.

An implementation of a model would extend BaseModel with any methods as needed. It is intended that there should be both a production version of the Model and testing versions implementing the same methods but returning test data.

## Controller abstraction and isolation

Controllers extend `chordataweb.interfaces.controller:BaseController`. The constructor accepts a dictionary for the persistent data store, the dictionary of global configuration data, and a list of instance objects of classes extending BaseModel. There can only be one instance of a specific Model class in the list.

The properties of the Controller are `self.session` for the session and `self.configuration` for the configuration. The list of Model instances is assigned to a property of `this`, which is the class name in all lowercase. It does make sense to create instances of the models in the controller class initialized without parameters; these inert instances will be replaced by functional ones by the constructor. If they are defined in the Controller, the IDE will know about the properties for auto-complete features.

### Application logic implementation methods

The `BaseController` defines methods to override with application-specific logic. There is a method for each HTTP Verb, as under a REST-style interface, each one does distinct operations. The verb handlers are `do_VERB(dict)`, all HTTP verbs defined: get, head, post, put, delete, connect, options, trace, and patch. In addition to the handlers for HTTP verbs, there is a `do_recurring_job(dict)` for handling recurring tasks and `_default(dict)` as a fall-back implementation for any unimplemented verb. The dict passed into the method is any input data. The methods may return any data type, but should remain decoupled from the server output, so typically return a dict.

If `_default()` is not overridden, its default implementation raises an exception because no application logic is implemented.

A single entry-point method is provided. Pass `run(data: dict, verb: str)` input data, and 'verb' is the HTTP verb name or 'job' for the recurring task handler. In a Route handler, the current verb is returned by `ServerEnvironment::get_verb()`