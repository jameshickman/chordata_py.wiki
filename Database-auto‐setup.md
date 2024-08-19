# Automatic database creation

If a configuration file is being used, setting the value of `auto_database_creation` to 1 will enable the automatic creation of a corresponding database upon the first access through a newly defined subdomain. At this point, it only works with subdomain-based multi-tenancy. To prevent the possibility of a DOS attack by requesting the creation of unlimited empty databases, a DNS lookup is performed on the requested hostname to confirm that it is a real Internet-accessible domain name.

# Automatic App schema and table creation

Any ChordataWeb App that uses the database (virtually all of them) should have an automatic database setup script. The setup procedure will be in `db_setup.py` in the App's root directory. The setup script must contain two functions.

`schema()` must return the name of the schema. The server uses this to check if the schema exists when the App is invoked.

`setup(Database)` If the schema does not exist in the database, this function is called, and it is passed the current database connection. It should use the `Database:create_schema()` method to create the schema and then perform operations to create and initialize the tables the App needs.