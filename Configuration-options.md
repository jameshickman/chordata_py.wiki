The ChordataWeb server is configured via optional JSON configuration files and OS environment variables. Vales in JSON configurations are either a constant value or the name of an OS environment variable. Any value starting with $ will be loaded from the named environment variable.

# Required Environment Variables for server core:

The following are required for the core application server:

### Database:

* `CHORDATA_DB_USER`
* `CHORDATA_DB_PASSWORD`
* `CHORDATA_DB_HOST`
* `CHORDATA_DB_PORT`

### Writable location for writing session data files:

* `CHORDATA_SESSION_PATH`

### Optional global JSON configuration file:

Support is provided to load any additional global configuration values by specifying the file in the environment variable `CHORDATA_CONFIG_FILE`