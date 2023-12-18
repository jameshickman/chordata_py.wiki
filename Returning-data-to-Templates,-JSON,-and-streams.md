Route handlers must return data and a metadata object to instruct the server on how to process and output the data. The handler must return a tuple with the first value of the data and, second, a dictionary of directives to process the data.

## Returning data with a template

The data object must be a dictionary of nested dictionaries and lists, but the ultimate data values must be a scaler; a string or number type. The metadata must have a 'template' and 'type' field. The value for 'template' needs to be the name of a template in the app's templates/ directory. If the template file's extension is '.html' it will be processed as Jinja2, and '.vtpl' as Velocity templates. The 'type' field needs to be a valid MIME type, typically 'text/html'.

## Return JSON data for an API end-point

Routes acting as REST API end-points return data encoded as JSON. JSON data is returned by setting the metadata field 'serviceOf' to 'json'. The same rules apply that the dictionaries and lists returned as data must only contain scaler types; strings, and numeric types.

## Return raw binary data

Raw data can be returned as either a string of bytes or an open file handler. To return raw data set the metadata field 'raw' to True.

## Return abstract TagBuilder set

An advanced technique is building the page in the abstract by nesting instances of chordate.tagbuilder:TagBuilder. When using TagBuilder set the 'etree' property of the metadata to the instance of TagBuilder. The tag tree will be compiled down to a Velocity template, so variable callouts in the Velocity style can be used, '$var_name'. The configuration variable 'CHOR_compile_cache' must point to a writable directory for the cached template.

## Returning custom headers

All the above support the 'headers' property in the metadata. The custom headers are encoded as a list of tuples; the first value is the name of the header, and the second is the value.

## Redirects

An HTTP 301 redirect can be easily done by setting the 'redirect' metadata field to a URL. In this case, the output data is ignored.