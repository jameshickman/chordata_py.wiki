# What is ChordataWeb?
ChordataWeb is a framework for modular web applications written in Python. ChordataWeb is less of a web framework in the sense that Django, Flask, and FastAPI are. ChordataWeb is an application foundation layer where a multi-tenancy architecture is mandatory. Business logic is in discrete units called “Apps”. Pub-sub communication between Apps allows them to combine into more complex and dynamic systems. All accessible HTTP end-points are secured by role-based access control per HTTP verb.

ChordataWeb is more opinionated than most true web frameworks in several ways. A specific base Database class is provided that any database implementation must be derived from. A default implementation for Postgres with SQLAlchemy is provided. A specific role-based access control mechanism is baked into the core of the route resolution system. However, loading the user's roles into the session is the responsibility of a log-in handling App.

If you are new, start with [the quick start guide](Quick-Start-Guide).

## Features
* Multi-tenancy from the ground up.
* Modular units of functionality.
* Core configuration is in OS environment variables.
* Optional configuration directives in a JSON config file; config values can load OS environment variables.
* Flexible route definition.
* Comprehensive role-based access control for each route by HTTP verb.
* Optional support is needed to create a new tenant database upon the first access through a new subdomain.
* Automatic generation of the database schema and tables when an App is installed.
* Support for Jinja, Velocity, and abstract element trees to return HTML and other formats.
* Fast serving of static files.
* Multi-threaded Scheduled Task Runner.
* Pub-sub infrastructure so Apps can coordinate without special configuration.
* Dependency Injection to modify core services without modifying the core system.
* Abstractions for Controllers and Models for easily testing and validating business logic.