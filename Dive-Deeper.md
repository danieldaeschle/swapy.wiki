### Shared Directory
If you want to share a directory directly over swapy you can simply use:
```Python
...
swapy.shared('shared')
...
```
In this case the directory `shared` will be accessable over `http://yourip/shared`.
If you use another directory instead of `shared` the endpoint will still be `/shared`.
As example you can share your `css` or `js` files over this directory.

### Environment Variables
You need global variables to get access from all modules?
Just use environment variables. It is very easy!

```Python
...
swapy.environment({
    'secret_key': 'crypto'
})
...
```
If you want to get access to this values you just have to do the following.
```Python
...
swapy.get_env('secret_key')  # returns 'crypto'
...
```

***
If you want to change a environment value while running you can use `swapy.set_env`.
```Python
...
swapy.set_env('my_key', 'my_value')
...
```

### SSL
**This is only for test purposes!**

All you need is your IP / Domain and optional a path to your cert files.
```Python
...
swapy.ssl('127.0.0.1')
...
```
With this you can use auto generated SSL certificates for tests.
If you don't define the path parameter you have to install the python library `OpenSSL` using pip or easy_install.

Otherwise you have to add the path to your certificates (without file endings).
```Python
...
swapy.ssl('127.0.0.1', 'path/to/cert')
...
```

### Middlewares
There are actually some built in middlewares like:
* JsonMiddleware
* HtmlMiddleware
* CorsMiddleware
* ExpectKeysMiddleware
(more coming)

Using middlewares is easy. First you habe to import the middleware you want and then use it for all routes.

```Python
...
from swapy.middlewares import HtmlMiddleware

swapy.use(HtmlMiddleware)
...
```
This middleware is only for all routes in the module where it is used.
If you want to exclude a route from this middleware define it above the `use` command.

```Python
...
# Not affected from JsonMiddleware
@on()
def root():
    return  'Hello swapy!'

use(JsonMiddleware)
...
```
If you include another module this will not be affected from the middleware too.
You have to use middlewares in every module seperatly.

### Exception Handlers
*Coming Soon...*

### Config
*Coming Soon...*

### Cookies
*Coming Soon...*

### Sessions
*Coming Soon...*