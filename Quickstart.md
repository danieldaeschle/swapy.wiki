### Minimal Application

There are multiple ways to do it (choose which you prefer):

```Python
from swapy import on, run

@on()
def root():
    return 'Hello swapy!'

if __name__ == '__main__':
    run()
```
**or**
```Python
import swapy

@swapy.on()
def root():
    return 'Hello swapy!'

if __name__ == '__main__':
    swapy.run()
```
`import swapy` imports the swapy module.

`@on()` registers the function as a route. `@on()` is the same as `@on('/')`.

`return 'Hello World!'` returns the String `Hello World` as response with `Content-Type: text/plain` header.

`run()` runs the test server. You can use `debug=True` for the debug and hot reload mode. Also `host='0.0.0.0'` and `port=80` are possible arguments.

### Routing
*Cooming Soon...*