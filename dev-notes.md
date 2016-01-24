# Development Notes

This is just a list of things that might be of interest.

## Usage
Right now imports have to use the full "path".

```python
# GOOD:
from Splonecli.Api.remotefunction import RemoteFunction

# BAD:
from Api.remotefunction import RemoteFunction
```
> Don't ask why.. This will be fixed

## Development
+ Currently Lists are not supported as arguments for run calls.
+ If a function is not annotated properly, The function will be ignored
+ A mechanism to store results locally could be nice

### WIP

+ Results may contain strings. Since we don't distinguish between strings and
binary data we have to find a mechanism to separate them later. (Or let users
  of the library handle this problem)

## Testing
+ If you register functions during a test, make sure you erase them afterwards:
 `RemoteFunction.remotefuncions = {}`

+ Make sure you test things only once. Especially if a function is mostly a wrapper,
a short test will be enough
