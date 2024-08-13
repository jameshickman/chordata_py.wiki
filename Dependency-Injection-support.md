ChordataWeb implements support to override the default implementation of classes using the `PackageManager` object. If the special OS environment variable CHORDATA_INJECTION_MAP points to a JSON file, that can redefine what package a class is loaded from.

## Injection file format

The JSON file uses a straightforward format, just an object that maps an old package string to a new one. For example, to change the default implementation for extracting the current tenant:

```
{
  "chordataweb.implementations.resolver": "chordataweb.implementations.uri_resolver"
}
```

## chordataweb.injector:PackageManager

The `PackageManager` object implements a polymorphic `get` method. When `get` is called with a single parameter, it returns the Python package. When a second parameter is passed, it is the name of the Class to load, and that Class is returned.

## Inject-able functionality in the Server

There are major core subsystems within the server that can be dynamically injected.

`Database` is by default implemented in `chordataweb.implementations.database`, it is possible to swap out the database for any implementation that extends `chordataweb.interfaces.BaseDatabase`.

`SessionManager` is default implemented in `chordataweb.implementations.session` and uses a local writable directory to pickle sessions into.

`ResolveTenant` is default implemented in `chordataweb.implementations.resolver` that implements multi-tenancy by the sub-domain segment of the hostname. An alternate implementation is in `chordataweb.implementations.uri_resolver`, which defines the tenant as the first route segment prefixed with an underscore.