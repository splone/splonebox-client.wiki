# Creating a Client
A client (or plug-in) is created using the `Plugin` class.

```python
from Splonecli.Api.plugin import Plugin

my_plugin = Plugin("<apikey>", "<name>", "<desc>", "<author>", "license")
```
#### Where:
+ *api key*: Api key (This is currently an identifier for the plug-in but should
  be irrelevant in future releases)
+ *name*: Name of the plug-in
+ *desc*: Description of the plug-in
+ *author*: Author of the plug-in
+ *license*: License of the plug-in

### Debugging
You may initialize your plug-in with the optional `debugging=True` parameter. This
will output some information using pythons built-in `logging` module.

```python
Plugin("<apikey>", "<name>", "<desc>", "<author>", "license", debugging=True)
```
