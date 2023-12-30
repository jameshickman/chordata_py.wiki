Data from the outside world is sent to a ChordataWeb route in several ways. The functions that handle routes are passed two parameters. The first is an instance of `chordataweb.server_env:ServerEnvironment`. The second is a dictionary of session data, and this session persists between requests.

## Getting data from ServerEnvironment

The ServerEnvironment object provides convenient methods to access request data.

### URL embedded data

`get_variables()` Returns a dictionary of data embedded in the route itself. In the route definition found in `routes.json`, path elements can define variable names using the {name} syntax, as is common in many web frameworks. For example: `index/{var1}/{var2}`

`get_query()` Returns a dictionary of the variables passed in the classic query string, the URL component after '?'. For example: `/hello_world/index?var1=1&var2=2`

### POSTed data

`get_data_type()` and `get_data()` If the request is an HTTP POST, `get_data_type()` will return either 'POST' or 'JSON'.

If the POST is sent with the MIME type of 'application/json' or 'text/json' the POST body is decoded as JSON and available by calling `get_data()` as a dict or list depending on the structure of the JSON payload.

If the data type is 'POST', the data returned by `get_data()` is Form data repacked into a convenient Python dictionary where each key is the NAME property of the Form element. For any field, that is not a file upload, the property 'upload' will be False, and the 'value' property will be either a string value or a list of strings. If the field is a File upload, the 'upload' field is True, the 'name' field is the original file name, and 'content' is an open file handler to the byte stream to read() from.

# Tutorial

TODO: Detailed step-by-step tutorial
