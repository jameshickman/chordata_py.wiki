# What is ChordataWeb?
ChordataWeb is a framework for modular web applications written in Python. Unlike most frameworks, a multi-tenancy architecture is mandatory. Functionality is in discrete units called “Apps”. Pub-sub communication between Apps allows them to combine into more complex and dynamic systems. All accessible HTTP end-points are secured by role-based access control per HTTP verb. ChordataWeb aims to be a solid foundation for enterprise-ready, modular web-based applications.

If you are new, start with [the quick start guide](Quick-Start-Guide).

## Features
* Multi-tenancy from the ground up.
* Modular units of functionality.
* All configuration is set in environment variables, never in configuration files.
* Flexible route definition.
* Comprehensive role-based access control for each route by HTTP verb.
* Automatic generation of the database schema and tables when an App is installed.
* Support for Jinja, Velocity, and abstract element trees to return HTML and other formats.
* Fast serving of static files.
* Multi-threaded Scheduled Task Runner.
* Pub-sub infrastructure so Apps can coordinate without special configuration.
* Dependency Injection to modify core services without modifying the core system.
* Abstractions for Controllers and Models for easily testing and validating business logic.