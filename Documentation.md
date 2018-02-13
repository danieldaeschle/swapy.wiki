

Version: `alpha-0.2.1`

* [swapy](https://github.com/danieldaeschle/swapy/wiki/Documentation#module-swapy)
* [swapy.wrappers](https://github.com/danieldaeschle/swapy/wiki/Documentation#module-swapywrappers)
* [swapy.middlewares](https://github.com/danieldaeschle/swapy/wiki/Documentation#module-swapymiddelwares)
* [swapy.testing](https://github.com/danieldaeschle/swapy/wiki/Documentation#module-swapytesting)
* [swapy._utils](https://github.com/danieldaeschle/swapy/wiki/Documentation#module-swapy_utils) (Internal use)

## Module `swapy`

####  `app() -> function`
Returns the built app

***

#### `config(cfg) -> None`
A short function for all other setting functions like: include, ssl, error, favicon etc.
It also handles the entry 'environment' key which can contains 'production' and 'development' or just global variables.
The variables can used by extensions.
'production' and 'development' are reserved variables in this case which you can't use if you don't want to separate that.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>cfg</td>
    <td>dict</td>
    <td>The config dict</td>
  </tr>
</table>

***

#### `environment() -> None`
Sets the given data as environment

The keys "production" and "development" are reserved.
All keys in "production" are used if the app runs without the debug=True.
I the other case "development" is used.

Example:
```Python
'production': {
    'host': '0.0.0.0'
},
'development': {
    'host': '127.0.0.1'
}
```

If the app starts without debug mode the "host" key with the value "0.0.0.0" is the priority value.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>data</td>
    <td>dict</td>
    <td></td>
  </tr>
</table>

***

#### `error(f) -> None`
Registers a function as error handler.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>f</td>
    <td>function</td>
    <td>Function should receive an Exception object as parameter</td>
  </tr>
</table>

***

#### `favicon(path) -> None`
Registers a route to the favicon.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>path</td>
    <td>str</td>
    <td>Path to the file</td>
  </tr>
</table>

***

#### `file(path, name=None) -> FileWrapper` [Ref](http://werkzeug.pocoo.org/docs/0.14/wsgi/#werkzeug.wsgi.FileWrapper)
Returns a file response.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>path</td>
    <td>str</td>
    <td>Path to the file</td>
  </tr>
  <tr>
    <td>name (optional)</td>
    <td>str</td>
    <td>Name of the file which will be returned. If it is None the name is like the real file name.</td>
  </tr>
</table>

***

#### `get_env(key) -> object`
Returns the value of the give key in environment variables.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>key</td>
    <td>str</td>
    <td></td>
  </tr>
</table>

***

#### `include(module, prefix='') -> None`
Includes a source module into the target module.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>module</td>
    <td>module</td>
    <td>The source module</td>
  </tr>
  <tr>
    <td>prefix (optional)</td>
    <td>str</td>
    <td>Routes from the source module will get the prefix in front of their route</td>
  </tr>
</table>

***

#### `not_found(f) -> None`
Registers a function as 404 error handler.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>f</td>
    <td>function</td>
    <td>Functionshould receive an Exception object as parameter</td>
  </tr>
</table>

***

#### `on(url='/', methods=('GET', 'POST', 'PUT', 'DELETE')) -> function`
Route registerer for all http methods.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>url (optional)</td>
    <td>str</td>
    <td></td>
  </tr>
  <tr>
    <td>methods (optional)</td>
    <td>list | tuple</td>
    <td>HTTP method</td>
  </tr>
</table>

***

#### `on_delete(url='/') -> function`
Route registerer for DELETE http method.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>url (optional)</td>
    <td>str</td>
    <td></td>
  </tr>
</table>

***

#### `on_get(url='/') -> function`
Route registerer for GET http method.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>url (optional)</td>
    <td>str</td>
    <td></td>
  </tr>
</table>

***

#### `on_post(url='/') -> function`
Route registerer for POST http method.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>url (optional)</td>
    <td>str</td>
    <td></td>
  </tr>
</table>

***

#### `on_put(url='/') -> function`
Route registerer for PUT http method.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>url (optional)</td>
    <td>str</td>
    <td></td>
  </tr>
</table>

***

#### `redirect(location, code=301) -> Response` [Ref](https://github.com/danieldaeschle/swapy/wiki/Documentation#class-response)
Returns a redirect response.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>location</td>
    <td>str</td>
    <td>Url where the user should be redirect</td>
  </tr>
  <tr>
    <td>code</td>
    <td>int</td>
    <td>HTTP status code which the server returns to the client. It should be any 3xx code. See more at Wikipedia - Http Status Codes.</td>
  </tr>
</table>

***

#### `render(file_path, **kwargs) -> str`
Returns a rendered HTML file.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>file_apth</td>
    <td>str</td>
    <td>Path to file including filename and extension</td>
  </tr>
  <tr>
    <td>kwargs</td>
    <td>object</td>
    <td>Additional arguments which will forward to the template</td>
  </tr>
</table>

***

#### `run(host='127.0.0.1', port=5000, debug=False, module_name=None) -> None`
Runs the app.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>host (optional)</td>
    <td>str</td>
    <td>IP Address where the server serves. '0.0.0.0' for public address.</td>
  </tr>
  <tr>
    <td>port (optional)</td>
    <td>int</td>
    <td>Additional arguments which will forward to the template</td>
  </tr>
  <tr>
    <td>debug (optional)</td>
    <td>bool</td>
    <td>Enables debug output and hot reload</td>
  </tr>
  <tr>
    <td>module_name (optional)</td>
    <td>str</td>
    <td>Starts the app from the specific module if given</td>
  </tr>
</table>

***

#### `set_env(key, value) -> None`
Sets a value for a key in the global environment

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>key</td>
    <td>str</td>
    <td></td>
  </tr>
  <tr>
    <td>value</td>
    <td>object</td>
    <td></td>
  </tr>
</table>

***

#### `shared(directory) -> None`
Registers a directory as shared.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>directory</td>
    <td>str</td>
    <td>Path to the directory</td>
  </tr>
</table>

***

#### `ssl(host='127.0.0.1', path=None) -> None`
Registers SSL.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>host</td>
    <td>str</td>
    <td>IP address of the server</td>
  </tr>
  <tr>
    <td>path</td>
    <td>str</td>
    <td>Path to the certificates. If it is None swapy generates certificates for development, but then you should have python OpenSSL installed.</td>
  </tr>
</table>

***

#### `use(*middlewares_) -> None`
Registers middlewares for global use.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>middlewares_</td>
    <td>list</td>
    <td>Arguments of middlewares (decorators)</td>
  </tr>
</table>

## Module `swapy.wrappers`
### class `Request(BaseRequest)`
Request class which inherits from werkzeug's request class. It adds the json function.

<table>
  <tr>
    <td><b>Attribute</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>session</td>
    <td><a href="http://werkzeug.pocoo.org/docs/0.14/contrib/sessions/#werkzeug.contrib.sessions.Session">Session</a></td>
    <td></td>
  </tr>
  <tr>
    <td>state</td>
    <td><a href="#">State</a></td>
    <td></td>
  </tr>
  <tr>
    <td>url_args</td>
    <td>dict</td>
    <td></td>
  </tr>
  <tr>
    <td>json</td>
    <td>dict</td>
    <td>Returns dict from json string if available</td>
  </tr>
  <tr>
    <td>secure_cookie</td>
    <td><a href="http://werkzeug.pocoo.org/docs/0.14/contrib/securecookie/#werkzeug.contrib.securecookie.SecureCookie">SecureCookie</a></td>
    <td>Returns the secure cookie object from werkzeug</td>
  </tr>
</table>
<br>

#### `get_secure_cookie() -> SecureCookie` [Ref](http://werkzeug.pocoo.org/docs/0.14/contrib/securecookie/#werkzeug.contrib.securecookie.SecureCookie)
Returns the secure cookie object from werkzeug.

***

### class `Response`
Example: `res = Response('content', 200, {'my_header': 'value'})`
<table>
  <tr>
    <td><b>Attribute</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>content</td>
    <td>str | <a href="http://werkzeug.pocoo.org/docs/0.14/wsgi/#werkzeug.wsgi.FileWrapper">FileWrapper</a></td>
    <td></td>
  </tr>
  <tr>
    <td>code</td>
    <td>int</td>
    <td></td>
  </tr>
  <tr>
    <td>headers</td>
    <td>dict</td>
    <td></td>
  </tr>
  <tr>
    <td>cookies</td>
    <td>dict</td>
    <td>Setter and getter property for cookies</td>
  </tr>
</table>
<br>

#### `__init__(content, code=200, headers=None) -> None`
<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>content</td>
    <td>str</td>
    <td></td>
  </tr>
  <tr>
    <td>code</td>
    <td>int (optional)</td>
    <td></td>
  </tr>
  <tr>
    <td>headers</td>
    <td>dict (optional)</td>
    <td></td>
  </tr>
</table>

#### `set_cookies(data) -> None`
Adds cookies to the current

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>data</td>
    <td>dict</td>
    <td></td>
  </tr>
</table>

#### `get_cookies() -> dict`
Returns all set cookies.

***

#### `response_from(args) -> Response` [Ref](https://github.com/danieldaeschle/swapy/wiki/Documentation#class-response)
Casts a result from a route function into a response object

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>args</td>
    <td>list, tuple | <a href="https://github.com/danieldaeschle/swapy/wiki/Documentation#class-response">Response</a></td>
    <td></td>
  </tr>
</table>

## Module `swapy.middelwares`

<table>
  <tr>
    <td><b>Attribute</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>JsonException</td>
    <td>function</td>
    <td>Alias for <a href="#json_exceptionerror---str">json_exception</a></td>
  </tr>
  <tr>
    <td>DefaultException</td>
    <td>function</td>
    <td>Alias for <a href="#default_exceptionerror---str">default_exception</a></td>
  </tr>
  <tr>
    <td>JsonMiddleware</td>
    <td>function</td>
    <td>Alias for <a href="#json_middlewaref---function">json_middleware</a></td>
  </tr>
  <tr>
    <td>HtmlMiddleware</td>
    <td>function</td>
    <td>Alias for <a href="#html_middlewaref---function">html_middleware</a></td>
  </tr>
  <tr>
    <td>CorsMiddleware</td>
    <td>function</td>
    <td>Alias for <a href="#cors_middlewaref---function">cors_middleware</a></td>
  </tr>
  <tr>
    <td>ExpectKeysMiddleware</td>
    <td>function</td>
    <td>Alias for <a href="#expect_keys_middlewaref---function">expect_keys_middleware</a></td>
  </tr>
</table>

***

#### `json_exception(error) -> str`
Exception middleware which returns the error as JSON string.
`-> {"message": error, "status_code": code}`

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>error</td>
    <td>Exception</td>
    <td>The exception object</td>
  </tr>
</table>

***

#### `default_exception(error) -> str`
Default exception middleware.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>error</td>
    <td>Exception</td>
    <td>The exception object</td>
  </tr>
</table>

***

#### `json_middleware(f) -> function`
Returns every output from an route which has the JSON middleware to a JSON string.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>f</td>
    <td>function</td>
    <td></td>
  </tr>
</table>

***

#### `html_middleware(f) -> function`
Appends a 'text/html' Content-Type header to each response from a route.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>f</td>
    <td>function</td>
    <td></td>
  </tr>
</table>

***

#### `cors_middleware(f) -> function`
Appends CORS headers to each response from a route.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>f</td>
    <td>function</td>
    <td></td>
  </tr>
</table>

***

#### `expect_keys_middleware(f) -> function`
Returns a 400 error to the client if the route function tries to get a key from an object and cause a KeyError.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>f</td>
    <td>function</td>
    <td></td>
  </tr>
</table>


## Module `swapy.testing`

#### `client(app) -> Client` [Ref](http://werkzeug.pocoo.org/docs/0.14/test/#werkzeug.test.Client)
Returns the werkzeug Client class with the Response class

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>app</td>
    <td>function</a></td>
    <td>The application function</td>
  </tr>
</table>

## Module `swapy._utils`

### class `Environment`
Environment class. I need it that it can be referenced.

<table>
  <tr>
    <td><b>Attribute</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>data</td>
    <td>dict</td>
    <td></td>
  </tr>
  <tr>
    <td>development</td>
    <td>dict</td>
    <td></td>
  </tr>
  <tr>
    <td>production</td>
    <td>dict</td>
    <td></td>
  </tr>
  <tr>
    <td>runtime_data</td>
    <td>dict</td>
    <td>Returns the whole data</td>
  </tr>
<br>

#### `__init__(_state, data=None, development=None, production=None) -> None`
<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>_state</td>
    <td><a href="https://github.com/danieldaeschle/swapy/wiki/Documentation#class-state">State</a></td>
    <td></td>
  </tr>
  <tr>
    <td>development (optional)</td>
    <td>dict</td>
    <td></td>
  </tr>
  <tr>
    <td>production (optional)</td>
    <td>dict</td>
    <td></td>
  </tr>
<br>

#### `__getitem__(item) -> object`
Returns the value by the given item

Example: `environment['my_item']`
<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>_state</td>
    <td><a href="https://github.com/danieldaeschle/swapy/wiki/Documentation#class-state">State</a></td>
    <td></td>
  </tr>
<br>
Version: `alpha-0.2.1`

* [swapy](https://github.com/danieldaeschle/swapy/wiki/Documentation#module-swapy)
* [swapy.wrappers](https://github.com/danieldaeschle/swapy/wiki/Documentation#module-swapywrappers)
* [swapy.middlewares](https://github.com/danieldaeschle/swapy/wiki/Documentation#module-swapymiddelwares)
* [swapy.testing](https://github.com/danieldaeschle/swapy/wiki/Documentation#module-swapytesting)
* [swapy._utils](https://github.com/danieldaeschle/swapy/wiki/Documentation#module-swapy_utils) (Internal use)

## Module `swapy`

####  `app() -> function`
Returns the built app

***

#### `config(cfg) -> None`
A short function for all other setting functions like: include, ssl, error, favicon etc.
It also handles the entry 'environment' key which can contains 'production' and 'development' or just global variables.
The variables can used by extensions.
'production' and 'development' are reserved variables in this case which you can't use if you don't want to separate that.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>cfg</td>
    <td>dict</td>
    <td>The config dict</td>
  </tr>
</table>

***

#### `environment() -> None`
Sets the given data as environment

The keys "production" and "development" are reserved.
All keys in "production" are used if the app runs without the debug=True.
I the other case "development" is used.

Example:
```Python
'production': {
    'host': '0.0.0.0'
},
'development': {
    'host': '127.0.0.1'
}
```

If the app starts without debug mode the "host" key with the value "0.0.0.0" is the priority value.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>data</td>
    <td>dict</td>
    <td></td>
  </tr>
</table>

***

#### `error(f) -> None`
Registers a function as error handler.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>f</td>
    <td>function</td>
    <td>Function should receive an Exception object as parameter</td>
  </tr>
</table>

***

#### `favicon(path) -> None`
Registers a route to the favicon.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>path</td>
    <td>str</td>
    <td>Path to the file</td>
  </tr>
</table>

***

#### `file(path, name=None) -> FileWrapper` [Ref](http://werkzeug.pocoo.org/docs/0.14/wsgi/#werkzeug.wsgi.FileWrapper)
Returns a file response.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>path</td>
    <td>str</td>
    <td>Path to the file</td>
  </tr>
  <tr>
    <td>name (optional)</td>
    <td>str</td>
    <td>Name of the file which will be returned. If it is None the name is like the real file name.</td>
  </tr>
</table>

***

#### `get_env(key) -> object`
Returns the value of the give key in environment variables.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>key</td>
    <td>str</td>
    <td></td>
  </tr>
</table>

***

#### `include(module, prefix='') -> None`
Includes a source module into the target module.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>module</td>
    <td>module</td>
    <td>The source module</td>
  </tr>
  <tr>
    <td>prefix (optional)</td>
    <td>str</td>
    <td>Routes from the source module will get the prefix in front of their route</td>
  </tr>
</table>

***

#### `not_found(f) -> None`
Registers a function as 404 error handler.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>f</td>
    <td>function</td>
    <td>Functionshould receive an Exception object as parameter</td>
  </tr>
</table>

***

#### `on(url='/', methods=('GET', 'POST', 'PUT', 'DELETE')) -> function`
Route registerer for all http methods.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>url (optional)</td>
    <td>str</td>
    <td></td>
  </tr>
  <tr>
    <td>methods (optional)</td>
    <td>list | tuple</td>
    <td>HTTP method</td>
  </tr>
</table>

***

#### `on_delete(url='/') -> function`
Route registerer for DELETE http method.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>url (optional)</td>
    <td>str</td>
    <td></td>
  </tr>
</table>

***

#### `on_get(url='/') -> function`
Route registerer for GET http method.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>url (optional)</td>
    <td>str</td>
    <td></td>
  </tr>
</table>

***

#### `on_post(url='/') -> function`
Route registerer for POST http method.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>url (optional)</td>
    <td>str</td>
    <td></td>
  </tr>
</table>

***

#### `on_put(url='/') -> function`
Route registerer for PUT http method.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>url (optional)</td>
    <td>str</td>
    <td></td>
  </tr>
</table>

***

#### `redirect(location, code=301) -> Response` [Ref](https://github.com/danieldaeschle/swapy/wiki/Documentation#class-response)
Returns a redirect response.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>location</td>
    <td>str</td>
    <td>Url where the user should be redirect</td>
  </tr>
  <tr>
    <td>code</td>
    <td>int</td>
    <td>HTTP status code which the server returns to the client. It should be any 3xx code. See more at Wikipedia - Http Status Codes.</td>
  </tr>
</table>

***

#### `render(file_path, **kwargs) -> str`
Returns a rendered HTML file.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>file_apth</td>
    <td>str</td>
    <td>Path to file including filename and extension</td>
  </tr>
  <tr>
    <td>kwargs</td>
    <td>object</td>
    <td>Additional arguments which will forward to the template</td>
  </tr>
</table>

***

#### `run(host='127.0.0.1', port=5000, debug=False, module_name=None) -> None`
Runs the app.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>host (optional)</td>
    <td>str</td>
    <td>IP Address where the server serves. '0.0.0.0' for public address.</td>
  </tr>
  <tr>
    <td>port (optional)</td>
    <td>int</td>
    <td>Additional arguments which will forward to the template</td>
  </tr>
  <tr>
    <td>debug (optional)</td>
    <td>bool</td>
    <td>Enables debug output and hot reload</td>
  </tr>
  <tr>
    <td>module_name (optional)</td>
    <td>str</td>
    <td>Starts the app from the specific module if given</td>
  </tr>
</table>

***

#### `set_env(key, value) -> None`
Sets a value for a key in the global environment

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>key</td>
    <td>str</td>
    <td></td>
  </tr>
  <tr>
    <td>value</td>
    <td>object</td>
    <td></td>
  </tr>
</table>

***

#### `shared(directory) -> None`
Registers a directory as shared.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>directory</td>
    <td>str</td>
    <td>Path to the directory</td>
  </tr>
</table>

***

#### `ssl(host='127.0.0.1', path=None) -> None`
Registers SSL.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>host</td>
    <td>str</td>
    <td>IP address of the server</td>
  </tr>
  <tr>
    <td>path</td>
    <td>str</td>
    <td>Path to the certificates. If it is None swapy generates certificates for development, but then you should have python OpenSSL installed.</td>
  </tr>
</table>

***

#### `use(*middlewares_) -> None`
Registers middlewares for global use.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>middlewares_</td>
    <td>function[]</td>
    <td>Arguments of middlewares (decorators)</td>
  </tr>
</table>

## Module `swapy.wrappers`
### class `Request(BaseRequest)`
Request class which inherits from werkzeug's request class. It adds the json function.

<table>
  <tr>
    <td><b>Attribute</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>session</td>
    <td><a href="http://werkzeug.pocoo.org/docs/0.14/contrib/sessions/#werkzeug.contrib.sessions.Session">Session</a></td>
    <td></td>
  </tr>
  <tr>
    <td>state</td>
    <td><a href="#">State</a></td>
    <td></td>
  </tr>
  <tr>
    <td>url_args</td>
    <td>dict</td>
    <td></td>
  </tr>
  <tr>
    <td>json</td>
    <td>dict</td>
    <td>Returns dict from json string if available</td>
  </tr>
  <tr>
    <td>secure_cookie</td>
    <td><a href="http://werkzeug.pocoo.org/docs/0.14/contrib/securecookie/#werkzeug.contrib.securecookie.SecureCookie">SecureCookie</a></td>
    <td>Returns the secure cookie object from werkzeug</td>
  </tr>
</table>
<br>

#### `get_secure_cookie() -> SecureCookie` [Ref](http://werkzeug.pocoo.org/docs/0.14/contrib/securecookie/#werkzeug.contrib.securecookie.SecureCookie)
Returns the secure cookie object from werkzeug.

***

### class `Response`
Example: `res = Response('content', 200, {'my_header': 'value'})`
<table>
  <tr>
    <td><b>Attribute</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>content</td>
    <td>str | <a href="http://werkzeug.pocoo.org/docs/0.14/wsgi/#werkzeug.wsgi.FileWrapper">FileWrapper</a></td>
    <td></td>
  </tr>
  <tr>
    <td>code</td>
    <td>int</td>
    <td></td>
  </tr>
  <tr>
    <td>headers</td>
    <td>dict</td>
    <td></td>
  </tr>
  <tr>
    <td>cookies</td>
    <td>dict</td>
    <td>Setter and getter property for cookies</td>
  </tr>
</table>
<br>

#### `__init__(content, code=200, headers=None) -> None`
<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>content</td>
    <td>str</td>
    <td></td>
  </tr>
  <tr>
    <td>code</td>
    <td>int (optional)</td>
    <td></td>
  </tr>
  <tr>
    <td>headers</td>
    <td>dict (optional)</td>
    <td></td>
  </tr>
</table>

#### `set_cookies(data) -> None`
Adds cookies to the current

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>data</td>
    <td>dict</td>
    <td></td>
  </tr>
</table>

#### `get_cookies() -> dict`
Returns all set cookies.

***

#### `response_from(args) -> Response` [Ref](https://github.com/danieldaeschle/swapy/wiki/Documentation#class-response)
Casts a result from a route function into a response object

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>args</td>
    <td>list, tuple | <a href="https://github.com/danieldaeschle/swapy/wiki/Documentation#class-response">Response</a></td>
    <td></td>
  </tr>
</table>

## Module `swapy.middelwares`

<table>
  <tr>
    <td><b>Attribute</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>JsonException</td>
    <td>function</td>
    <td>Alias for <a href="#json_exceptionerror---str">json_exception</a></td>
  </tr>
  <tr>
    <td>DefaultException</td>
    <td>function</td>
    <td>Alias for <a href="#default_exceptionerror---str">default_exception</a></td>
  </tr>
  <tr>
    <td>JsonMiddleware</td>
    <td>function</td>
    <td>Alias for <a href="#json_middlewaref---function">json_middleware</a></td>
  </tr>
  <tr>
    <td>HtmlMiddleware</td>
    <td>function</td>
    <td>Alias for <a href="#html_middlewaref---function">html_middleware</a></td>
  </tr>
  <tr>
    <td>CorsMiddleware</td>
    <td>function</td>
    <td>Alias for <a href="#cors_middlewaref---function">cors_middleware</a></td>
  </tr>
  <tr>
    <td>ExpectKeysMiddleware</td>
    <td>function</td>
    <td>Alias for <a href="#expect_keys_middlewaref---function">expect_keys_middleware</a></td>
  </tr>
</table>

***

#### `json_exception(error) -> str`
Exception middleware which returns the error as JSON string.
`-> {"message": error, "status_code": code}`

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>error</td>
    <td>Exception</td>
    <td>The exception object</td>
  </tr>
</table>

***

#### `default_exception(error) -> str`
Default exception middleware.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>error</td>
    <td>Exception</td>
    <td>The exception object</td>
  </tr>
</table>

***

#### `json_middleware(f) -> function`
Returns every output from an route which has the JSON middleware to a JSON string.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>f</td>
    <td>function</td>
    <td></td>
  </tr>
</table>

***

#### `html_middleware(f) -> function`
Appends a 'text/html' Content-Type header to each response from a route.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>f</td>
    <td>function</td>
    <td></td>
  </tr>
</table>

***

#### `cors_middleware(f) -> function`
Appends CORS headers to each response from a route.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>f</td>
    <td>function</td>
    <td></td>
  </tr>
</table>

***

#### `expect_keys_middleware(f) -> function`
Returns a 400 error to the client if the route function tries to get a key from an object and cause a KeyError.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>f</td>
    <td>function</td>
    <td></td>
  </tr>
</table>


## Module `swapy.testing`

#### `client(app) -> Client` [Ref](http://werkzeug.pocoo.org/docs/0.14/test/#werkzeug.test.Client)
Returns the werkzeug Client class with the Response class

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>app</td>
    <td>function</a></td>
    <td>The application function</td>
  </tr>
</table>

## Module `swapy._utils`

### class `Environment`
Environment class. I need it that it can be referenced.

<table>
  <tr>
    <td><b>Attribute</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>data</td>
    <td>dict</td>
    <td></td>
  </tr>
  <tr>
    <td>development</td>
    <td>dict</td>
    <td></td>
  </tr>
  <tr>
    <td>production</td>
    <td>dict</td>
    <td></td>
  </tr>
  <tr>
    <td>runtime_data</td>
    <td>dict</td>
    <td>Returns the whole data</td>
  </tr>
</table>
<br>

#### `__init__(_state, data=None, development=None, production=None) -> None`
<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>_state</td>
    <td><a href="https://github.com/danieldaeschle/swapy/wiki/Documentation#class-state">State</a></td>
    <td></td>
  </tr>
  <tr>
    <td>data</td>
    <td>dict</td>
    <td></td>
  </tr>
  <tr>
    <td>development (optional)</td>
    <td>dict</td>
    <td></td>
  </tr>
  <tr>
    <td>production (optional)</td>
    <td>dict</td>
    <td></td>
  </tr>
</table>
<br>

#### `__repr__() -> dict`
Returns the whole data.

<br>

#### `__setitem__(key, value) -> object`
Sets a value for the given key in this environment.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>key</td>
    <td>str</td>
    <td></td>
  </tr>
  <tr>
    <td>value</td>
    <td>object</td>
    <td></td>
  </tr>
</table>
<br>

#### `get(key) -> object`
Returns the value by the given key.

Example: `environment['my_item']`

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>key</td>
    <td>str</td>
    <td></td>
  </tr>
</table>
<br>

#### `parse(data) -> None`
Parses the environment dict data into this class.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>data</td>
    <td>dict</td>
    <td></td>
  </tr>
</table>
<br>

#### `set(key, value, runtime=None) -> None`
Sets a value for the given key in this environment.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>key</td>
    <td>str</td>
    <td></td>
  </tr>
    <tr>
    <td>value</td>
    <td>object</td>
    <td></td>
  </tr>
  <tr>
    <td>runtime</td>
    <td>str (optional)</td>
    <td>Should be 'development' or 'production'</td>
  </tr>
</table>

***

### class `State`
 State for every module.
<table>
  <tr>
    <td><b>Attribute</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>url_map</td>
    <td><a href="http://werkzeug.pocoo.org/docs/0.14/routing/#werkzeug.routing.Map">Map</a></td>
    <td></td>
  </tr>
  <tr>
    <td>middlewares</td>
    <td>list</td>
    <td></td>
  </tr>
  <tr>
    <td>on_error</td>
    <td>function</td>
    <td></td>
  </tr>
  <tr>
    <td>on_not_found</td>
    <td>function</td>
    <td></td>
  </tr>
  <tr>
    <td>routes</td>
    <td>dict</td>
    <td></td>
  </tr>
  <tr>
    <td>ssl</td>
    <td>str | tuple(str, str)</td>
    <td></td>
  </tr>
  <tr>
    <td>shared</td>
    <td>str</td>
    <td></td>
  </tr>
  <tr>
    <td>environment</td>
    <td><a href="https://github.com/danieldaeschle/swapy/wiki/Documentation#class-environment">Environment</a></td>
    <td></td>
  </tr>
  <tr>
    <td>debug</td>
    <td>bool</td>
    <td></td>
  </tr>
</table>

***

#### `build_app(module) -> function`
Returns the built app.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>module</td>
    <td>str</td>
    <td>Name of the module</td>
  </tr>
</table>

***

#### `caller() -> str`
Returns the name of the module which calls swapy.

***

#### `caller_frame() -> Frame` [Ref](https://docs.python.org/3/library/inspect.html?highlight=f_back#types-and-members)
Returns the frame of the module which calls swapy.

***

#### `environment(module, data) -> None`
Sets the environment data to the given module.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>module</td>
    <td>str</td>
    <td>Name of the module</td>
  </tr>
  <tr>
    <td>data</td>
    <td>dict</td>
    <td></td>
  </tr>
</table>

***

#### `error(module, f) -> None`
Sets the given function to the given module as error handler.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>module</td>
    <td>str</td>
    <td>Name of the module</td>
  </tr>
 <tr>
	<td>f</td>
    <td>function</td>
    <td>The function which will be set for the module as error handler</td>
  </tr>
</table>

***

#### `error_handler(e, module) -> None`
Handles the errors at requests.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
	<td>e</td>
    <td>Exception</td>
    <td></td>
  </tr>
  <tr>
    <td>module</td>
    <td>str</td>
    <td>Name of the module</td>
  </tr>
</table>

***

#### `favicon(module, path) -> None`
Registers route for favicon.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>module</td>
    <td>str</td>
    <td>Name of the module</td>
  </tr>
 <tr>
	<td>path</td>
    <td>str</td>
    <td>Path to favicon file</td>
  </tr>
</table>

***

#### `find_route(name) -> Rule | None` [Ref](http://werkzeug.pocoo.org/docs/0.14/routing/#werkzeug.routing.Rule)
Returns the route by name (url).

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>name</td>
    <td>str</td>
    <td>URL of the route</td>
  </tr>
</table>

***

#### `include(module, target, prefix='') -> None`
Includes all functions from source module into the target module.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>module</td>
    <td>str</td>
    <td>Name of the source module</td>
  </tr>
  <tr>
    <td>target</td>
    <td>str</td>
    <td>Name of the target module</td>
  </tr>
  <tr>
    <td>prefix</td>
    <td>str (optional)</td>
    <td>Route prefix for functions of the source module</td>
  </tr>
</table>

***

#### `init(module) -> None`
Adds a [state](#class-state) object for every module into the modules list.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>module</td>
    <td>str</td>
    <td>The name of the module which should be initialized</td>
  </tr>
</table>

***

#### `not_found(module, f) -> None`
Registers "not found" function for the 404 error.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>module</td>
    <td>str</td>
    <td>Name of the module</td>
  </tr>
  <tr>
    <td>f</td>
    <td>function</td>
    <td>Function which will be registered</td>
  </tr>
</table>

***

#### `not_found_handler(e, module) -> Response | Exception` 
Error handler if the route is not found and returns a werkzeug Response object or an exception object.


<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>e</td>
    <td>Exception</td>
    <td></td>
  </tr>
  <tr>
    <td>module</td>
    <td>str</td>
    <td>Name of the module</td>
  </tr>
</table>

***

#### `register_route(module, url='/', methods=('GET', 'POST', 'PUT', 'DELETE')) -> function`
Adds a route to the module which calls this and returns the decorator which registers a function.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>module</td>
    <td>str</td>
    <td>name of the module</td>
  </tr>
  <tr>
    <td>url (optional)</td>
    <td>str</td>
    <td></td>
  </tr>
  <tr>
    <td>methods (optional)</td>
    <td>list | tuple</td>
    <td>HTTP methods as strings</td>
  </tr>
</table>

***

#### `shared(frame, directory) -> None`
Adds a directory as shared for the given module.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>frame</td>
    <td>Frame</td>
    <td>Frame of the module</td>
  </tr>
  <tr>
    <td>directory</td>
    <td>str</td>
    <td>Absolute path or relative path</td>
  </tr>
</table>

***

#### `ssl(module, host='127.0.0.1', path=None) -> None`
Adds SSL support for development.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>module</td>
    <td>str</td>
    <td>Name of the module</td>
  </tr>
  <tr>
    <td>host (optional)</td>
    <td>str</td>
    <td>Domain or IP of the server</td>
  </tr>
  <tr>
    <td>path (optional)</td>
    <td>str</td>
    <td>Path to cert files (without .crt and .key ending). If empty you have to install python OpenSSL lib.</td>
  </tr>
</table>

***

#### `state(module) -> State` [Ref](#class-state)
Returns state of the given module.

<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>module</td>
    <td>str</td>
    <td>Name of the module</td>
  </tr>
</table>

***

#### `use(*middlewares_) -> None`
Registers middlewares.


<table>
  <tr>
    <td><b>Parameter</b></td>
    <td><b>Type</b></td>
    <td><b>Desctiption</b></td>
  </tr>
  <tr>
    <td>module</td>
    <td>str</td>
    <td>Name of the module</td>
  </tr>
    <td>middlewares_</td>
    <td>list</td>
    <td>List of decorators / middlewares (functions)</td>
  </tr>
</table>