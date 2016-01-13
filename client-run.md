# Calling a Remote Function
To call a remote function you use the plug-ins `run` method. Let's call
the "add function" we registered earlier:

```python
# ... make sure plug-in is registered and connected!
# Note here as well, the apikey should be obsolete soon
result = plug.run("<apikey>", "add", [5,11])

res = result.get_result() # blocking by default

if(res[0] == -1):
  # handle error
  print(res[1][0]) # error number
  print(res[1][1]) # error message
else:
  assert(res[1][0] == 16)
```
The `Result` class has some methods you should check out.

*Note: Run calls are asynchronous by default!*
