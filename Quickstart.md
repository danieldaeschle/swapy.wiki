## Minimal Application

There are multiple ways to create a minimal application (choose which you prefer):

**Import every function**
```Python
from swapy import on, run

@on()
def root():
    return 'Hello swapy!'

if __name__ == '__main__':
    run()
```
**Only import the module**
```Python
import swapy

@swapy.on()
def root():
    return 'Hello swapy!'

if __name__ == '__main__':
    swapy.run()
```

***

`import swapy` imports the swapy module.

`@on()` registers the function as a route. `@on()` is the same as `@on('/')`.

`return 'Hello World!'` returns the string `Hello World` as response with `Content-Type: text/plain` header.

`run()` runs the test server. You can use `debug=True` for the debug and hot reload mode. Also `host='0.0.0.0'` and `port=80` are possible arguments.

## Routing
You can create multiple functions with the same name. It doesn't matter how the name is.
```Python
...
@on(methods=['GET'])
def root():
    return 'Hello swapy!'

@on(methods=['POST'])
def root():
    return 'Created swapy!'

@on(methods=['DELETE'])
def root():
    return 'Removed swapy!'
...
```
This is **ugly**! There are two other ways to do it. I prefer the last one but the next one is shorter :)

On the next example you see that the function root gets the parameter `reg`. It is the parameter for the request object. You can use it but you don't have to, like you see in other examples.
```Python
...
@on()
def root(req):
    if req.method == 'GET':
        return 'Hello swapy!'
    if req.method == 'POST':
        return 'Created swapy!'
    if req.method == 'DELETE':
        return 'Removed swapy!'
...
```
```Python
...
@on_get()
def root():
    return 'Hello swapy!'

@on_post()
def root():
    return 'Created swapy!'

@on_delete()
def root():
    return 'Removed swapy!'
...
```
The difference between the first and the last example is that ˋ@on()ˋ can route multiple HTTP methods (as defaukt it routes alls methods) comparing to ˋ@on_get()ˋ. ˋ@on_get()ˋ can only route one HTTP method.

***

Another nice feature is that you can add multiples routes to one function. Look at the next example!
```Python
...
@on()
@on('/home')
def index():
    return 'Welcome to swapy!'
...
```

## Modules
You can create multiple files like this. An example of a project structure:
```
myproject/
  - app.py
  - authentication.py
```
Now you want to include the `authentication` module into the `app` module.
```Python
from swapy import include
import authentication

include(authentication)
...
```
What does it do?
It merges the route rules from `authentication` into `app`.

If you want to set a prefix for the `authentication` module in `app` just use:
```Python
...
include(authentication, prefix='auth')
...
```
Pretty easy! ❤️