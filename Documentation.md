Version: `alpha-0.2`

* [swapy](https://github.com/danieldaeschle/swapy/wiki/Documentation/_edit#module-swapy)
* [swapy.wrappers](https://github.com/danieldaeschle/swapy/wiki/Documentation/_edit#module-swapywrappers)
* [swapy.middlewares](https://github.com/danieldaeschle/swapy/wiki/Documentation/_edit#module-swapymiddelwares)
* [swapy.testing](https://github.com/danieldaeschle/swapy/wiki/Documentation/_edit#module-swapytesting)
* [swapy._utils](https://github.com/danieldaeschle/swapy/wiki/Documentation/_edit#module-swapy_utils)

## Module `swapy`

####  `app() -> callable`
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
   'production': {
       'host': '0.0.0.0'
    },
    'development': {
        'host': '127.0.0.1'
    }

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
    <td>callable</td>
    <td>Callable should receive an Exception object as parameter</td>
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

#### `file(path, name=None) -> FileWrapper`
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
    <td>callable</td>
    <td>Callable should receive an Exception object as parameter</td>
  </tr>
</table>

***

#### `on(url='/', methods=('GET', 'POST', 'PUT', 'DELETE')) -> callable`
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

#### `on_delete(url='/') -> callable`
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

#### `on_delete(url='/') -> callable`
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
</table>#

***

#### `on_get(url='/') -> callable`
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

#### `on_post(url='/') -> callable`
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

#### `on_put(url='/') -> callable`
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

#### `redirect(location, code=301) -> Response`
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
    <td>callable[]</td>
    <td>Arguments of middlewares (decorators)</td>
  </tr>
</table>

## Module `swapy.wrappers`
*Coming Soon...*

## Module `swapy.middelwares`
*Coming Soon...*

## Module `swapy.testing`
*Coming Soon...*

## Module `swapy._utils`
*Coming Soon...*