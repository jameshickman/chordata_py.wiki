Routes are defined in the App's `routes.json` file. The 'permissions' property is optional but provides access control when defined. See the example from the app skeleton:
```
{
    "index": {
        "package": "main",
        "function": "index",
        "permissions": {
            "get": [],
            "post": [],
            "delete": [],
            "default": []
        }
    }
}
```

Where a permission list is empty, there are no permission restrictions. The value of permissions can be a list; in that case, it applies to all requests. When a dictionary of HTTP verb names, each verb has distinct permissions. The default value is a fallback for any verbs not otherwise defined. The permission list is a list of roles a user belongs to, and the user must be a member of all roles in the list to be granted access.