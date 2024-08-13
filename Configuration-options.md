The ChordataWeb server is configured via optional JSON configuration files and OS environment variables. Values in JSON configurations are either constants or the name of an OS environment variable. Any value starting with $ will be loaded from the named environment variable.

# Required Environment Variables for server core:

The following are required for the core application server:

### Database:

* `CHORDATA_DB_USER` - Database username.
* `CHORDATA_DB_PASSWORD` - Database password.
* `CHORDATA_DB_HOST` - Database hostname.
* `CHORDATA_DB_PORT` - Port.

### Writable location for writing session data files:

* `CHORDATA_SESSION_PATH` - Must be a writable directory.
* `CHORDATA_SESSION_TIMEOUT` - Session timeout in seconds.

### Optional global JSON configuration file:

Support is provided to load any additional global configuration values by specifying the file in the environment variable `CHORDATA_CONFIG_FILE`