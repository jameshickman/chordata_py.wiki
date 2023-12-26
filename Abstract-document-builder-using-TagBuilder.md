ChordataWeb features an advanced abstract builder for HTML interface construction. The advantages of this approach over classic templates include making tag mismatch impossible, interfaces can be easily composed at run time, and integration to the multilingual subsystem.

## chordataweb.tagbuilder:TagBuilder

This class abstracts building a node in the HTML DOM. By default the constructor creates a new DIV, otherwise pass the name of the tag to build. The following methods provide facilities for properties, setting the text, adding child nodes, etc. 

`add_attributes(dict)` Set attributes on the node by passing a dictionary to build the properties from. Can be called multiple times and dictionaries are merged.

`add_data(dict)` Almost the same as above, but prepends the property name with 'data-' to conform with correct HTML conventions for custom properties.

`set_text(str)` Sets the text within the tag. If called again replaces the text.

`add_child((TagBuilder, list))` Add one instance of TagBuilder or a list of TagBuilder instances.

All methods return the current TagBuilder instance and can be chain called.

## Automatic conversion of XHTML to Python code

The ChordataWeb command-line utility `chordate_tool` provides the ability to convert an XML strict XHTML file into a set of nested instantiation of TagBuilder. A specific sub-set of the input XHTML file can be extracted by specifying an xpath search. Without an xpath path the entire file is converted. The code is written to the stdout.

Example of converting an entire XHTML file:

`$ chordate_tool html2code input.html`

Extracting a specific subset of the page, extract just the navigation tag:

`$ chordate_tool html2code input.html body/nav`

## Conversion automation

The source XHTML file can contain a block of configuration that automatically writes a Python source file with functions that return extracted parts of the input file encoded as nested TagBuilder instances. These functions need to be passed an instance of Translate to apply translation services to any text content. Automation is followed if no xpath search specified on the command-line.

### Automation block

At the top of your XHTML input file the automation directive is JSON encoded data inside an XML/HTML comment as per the following example:

```
<!-- {
    "target": "login_profile_interface",
    "widgets": {
        "login": "body/section[@id='user-login-form']",
        "information": "body/section[@id='user-profile-widget']",
        "account_form": "body/section[@id='user-form-widget']"
    }
} -->
```

This will write the resultant code to `login_profile_interface.py`. The keys under 'widgets' are the names of the functions, and the value is the Xpath that selects the DOM element to convert.

## Include tag

TODO: How to use the include tag in source XHTML

# Caching wrapper

TODO: Advanced performance caching add-on