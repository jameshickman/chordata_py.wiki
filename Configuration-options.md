The ChordataWeb server is configured exclusively via OS environment variables. This eliminates the potential for sensitive credentials to access databases, APIs, and services from ending up in project files that may accidentally end up in the code repository.

All environment variables with ChordataWeb configuration must be named starting with 'CHOR_'

## Core configuration values

### Mandatory configuration variables

`CHOR_session_path` - Writable directory to store sessions for the default session implementation.

`CHOR_database_host`, `CHOR_database_port`, `CHOR_database_user`, `CHOR_database_password` - All required to connect to the database. The specific name of the database connected to is defined by the tenant name from the request.

### Optional core configuration fields

`CHOR_default_route` Define a route to forward to if no route from an incoming HTTP request.

`CHOR_login` If a request comes in for a permission-secured route that is not a JSON request, and is access denied, redirect the user to this route with the original request passed on a query variable.

`CHOR_forward_to_var` For the above, define the variable name used to pass the original URL to the log-in route.

`CHOR_user_landing` Specify the default Route to direct the user to on a successful log-in. Typically a user dashboard/profile page.

`CHOR_compile_cache` If using the TagBuilder to construct HTML output, a writable cache directory needs to be defined.

`CHOR_tenant_database` A SQLite3 database file with a table called 'tenants' with an ID column and column named 'tenant'.  This is an index of your defined Tenant databases. Needed for scheduled tasks and option for requests to use an ID number to reference the Tenant. Not required if configured for LDAP mode.

`CHOR_language_db` An SQLite3 database with a table named 'translation'. This table requires one text type column named 'en_us', and a text type column for the language code of any language you will be providing translations for.

`CHOR_email_host`, `CHOR_email_port`, `CHOR_email_user`, `CHOR_email_password`, `CHOR_email_secured` The definition for an outgoing SMTP email server to send messages through. 'email_secured' needs to be 'True' when the SMTP server requires authentication to access.

`CHOR_email_from` Default from email address.

## Special configuration values

### Dependency injection map

`CHOR_INJECTION_MAP` Path and name to a JSON file that remaps packages for both the core system and apps.

## Custom variable fields

`CHOR_custom_keys` Provides a list of variable names that are also loaded from the environment variables. This is set to a string of names WITHOUT the 'CHOR_' name prefix, separated by the ':' character.

Example: "CHOR_custom_keys=ldap_server_url:ldap_domain:ldap_tld:ldap_bind_user:ldap_bind_password" to pass the values needed to use the LDAP utility module.