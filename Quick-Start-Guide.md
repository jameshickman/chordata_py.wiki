This page is a guide to get you up and running, developing against the ChordataWeb framework once you have the basics covered.

## Installing ChordataWeb

TODO: ChordataWeb is installed as any other Python library using PIP.

```
$ pip install chordataweb
```

Installing from GIT: Clone the chordata_py repo, place it in the same directory your project's directory is in, and use PIP to install from a local source.

```
$ mkdir my_project
$ git clone https://github.com/jameshickman/chordata_py.git
$ cd my_project
$ python3 -m venv venv
$ source venv/bin/activate
$ pip install ../chordata_py
```

The package provides three executable commands:

`chordate_tool` is a command line tool to create a ChordataWeb project directory structure and generate App skeletons.

`chordate_server` – Server executable. Must be invoked from the command line OR via a uWSGI ini file within the the project root directory.

`chordate_interval` - Scheduled task runner. Appropriate environment variables must be set before running.

## Minimal Configuration

ChordataWeb requires a configuration that can work with multi-tenancy. The database is the tenant's name. The default resolver uses the sub-domain of the request hostname. For a minimal development configuration, create a record in /etc/hosts resolving to localhost via a custom hostname with a subdomain.


For example:
```
127.0.0.1      demo.host.dev
```

The tenant database will be “demo”. A better, if paid, solution is running a development reverse proxy like Ngrok.io.

Configuration values must be defined in OS environment variables before the server starts. The minimal configuration establishes the connection to the database and writable directory to store session data.

### Required configuration values:

CHOR_session_path = /writable/directory

CHOR_session_timeout = session timeout in seconds

CHOR_database_host = postgres_hostname

CHOR_database_port = 4532 (or custom Postgres port)

CHOR_database_user = DB user name

CHOR_database_password = DB password

A database named the same as the tenant must exist, and the database user needs permission to create schemas, tables, and indexes.

### Setting up a Project

To initialize a project built with ChordataWeb, create a new directory for it and run the initialization command line:

```
$ chordate_tool init
```

This command creates the package for the apps to install and the static/_global directory for serving static files available to all tenant instances. Inside static/, other directories are the same as the tenant name and provide static files specific to a tenant.

Once the above requirements are satisfied, the server can be started from the command line. Optionally, the port number can be passed. Otherwise, the server starts on port 5000. For example:

```
$ chordate_server
```

## Creating and Anatomy of an App

The chordate_tool also allows the creating of a minimal new app using the create operation. For example:

```
$ chordate_tool create hello_world
```

After running this command in your project’s root directory, a hello_world package will be created under apps.

Assuming you have followed the previous directions, after restarting the server executable, the hello world output will be available at `http://demo.host.dev:5000/hello_world/index`

### Routes and Access Control

Every App must have a `routes.json` file. This file defines the routes and what package and function to call. The route string can contain place-holders marked as {var_name}. For each route key, there is an object that must have the “package” and “function” keys. The package is typically a Python file in the App’s root directory. Optionally, a “permissions” property can define access permissions. The permission key is to an object with properties for each HTTP method, and each is a list of roles the user must belong to for access. An empty list means no access control. Finally, there is a “default” key for any HTTP verb that is not defined. Review the routes.json file generated in the skeleton App.

### Handler Functions

The Python files that implement the handlers functions are specified in a route record. Handler functions must accept two parameters: one is an instance of ServerEnvironment, and the second is a dict of session data. The session dict persists between calls in a cookie-tracked session.

### The ServerEnvironment object

The first parameter passed a handler function is an instance of the ServerEnvironment object. This object provides convenient high-level methods to access the data passed into the application, the general information from the server’s environment and run-time, and utility objects.

Methods of chordataweb.server_env:ServerEnvironment:

`get_environment()`
Return all WSGI and OS environment values in a dict. Very low-level and rarely accessed directly.

`get_configuration()`
Return the dict of configuration variables parsed from the environment variables. There is additional processing, so this is the better means of getting to essential configuration parameters.

`get_cookies()`
Return the dict of cookie values passed in from the web browser.

`get_url()`
Returns a string with the original request URL value.

`get_database()`
Returns the instance of the BaseDatabase object connected to the current database.

`get_tenant()`
Returns the current tenant name string.

`get_working_directory()`
Returns the root directory the server is running in as a string.

`get_injection_manager()`
Returns the instance of PackageManager. This can be used to request Classes, and if a custom override is defined, the override version is returned.

`get_variables()`
Returns a dict of values embedded in the route.

`get_query()`
Returns a dict of values from the URL query string.

`get_event_manager()`
Returns the instance of EventManager that can be used to send messages to other Apps using the pub-sub mechanism.

`get_data_type()`
If the request was an HTTP POST it can be either Form data or a JSON payload. If a form post this returns “POST” and if JSON returns “JSON”, otherwise False.

`get_data()`
Return a dict that is either the data passed as JSON or a dict of fields from the POST data.

`get_verb()`
Returns the name of the HTTP verb. 

*If the data was a Form POST:*

The keys of the dict are from the ‘name’ property of the form field and have a value of a dict with the properties of ‘upload’ that is False for all non-file fields and ‘value’ that is either a string or a list of strings.

In the case of a file field, the ‘upload’ value will be True. The ‘name’ field is the original file name, and the ‘content’ is an open file handler from which the content of the file can be read from.

### Returning data and pages

Every handler function must return a tuple of two dicts. The first dict is data, the data to be returned or merged into a template, and it can be raw binary data or open file handler too. The second one is a metadata object instructing how to return the data.

*Medata options:*

* `{'serviceOf': 'json'}` – Serialize the data as JSON.
* `{'template': '<template_file>', 'type': '<mime>'}` – Merge the data into a template and set the mime type.
* `{'raw': True}` – The returned data is raw binary data or an open file handle.
* `{'redirect': '<url>'}` – HTTP redirect to another URL.
* `{'etree': <TagBuilder>, 'type': '<mime>'}` – Advanced technique to build abstract XML/HTML using nested instances of chordate.tagbuilder:TagBuilder.

All modes of the meta dict can optionally have a “headers” property containing a list of tuples of keys and values sent back to the browser.

Two template syntaxes are supported. If the file has the extension '.html', it is processed as a Jinja2 template, and files with a ‘.vtpl’ are processed as Velocity templates. TagBuilder is an abstract class for defining XML/HTML tag structures that compile to a cached Velocity template.

Templates are in the App’s templates directory.

## Accessing the database

get_database() returns the instance of Database connected to the current tenant database.

Database methods:

`get_engine()`
Returns the engine instance, typically the database driver object.

`get_connection()`
Returns the connection instance to perform query operations with.

`schema_exists(<schema_name>)`
Tests if the schema exists in the current database. Returns a Boolean.

`create_schema(<schema_name>)`
Create a schema.

`get_orm_type()`
Returns the name of the ORM library in use, by default ChordataWeb uses “SQLAlchemy”
