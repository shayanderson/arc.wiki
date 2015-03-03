# Arc / Cores
### Create a Core
Arc *cores* are used to group a specific set of response classes and other controls. Here is an example of how to create and register a core, this is done in the `/index.php` file in the `try/catch` statement
```php
[...]
try
{
	// init core
	$core = new \Arc\Core('testcore', 1);

	// register core
	\Arc\Server::registerCore($core);

	// run dispatcher
	\Arc\Server::dispatch(new \Arc\Route($_SERVER['REQUEST_URI']));
}
catch(\Exception $ex)
{
[...]
```
In this example we set the name of the core to `testcore`. This means that to access the API core all requests will need to start with `http://your-server/testcore`. The `1` value after the `testcore` name is a *Xap* database connection ID.

Multiple cores can easily be used, for example:
```php
	// init cores
	$core = new \Arc\Core('testcore', 1);
	$core2 = new \Arc\Core('mycore', 2);

	// register core
	\Arc\Server::registerCore($core);
	\Arc\Server::registerCore($core2);
```
This would allow for two API core access points of: `http://your-server/testcore/[request]` and `http://your-server/mycore/[request]`

### Writer
The default *writer*, or response data format, is `\Arc\Writer\Json` (JSON). To change the default writer simply do something like:
```php
	// init core
	$core = new \Arc\Core('testcore', 1);
	// change core writer
	$core->writer = new \Arc\Writer\String;
	// register core
	\Arc\Server::registerCore($core);
```
> All writer types like `Json`, `SerializedArray`, `SerializedObject` and `String` can be found in the `_app/vendor/Arc/Writer` directory.

### Hook File
A *pre-action* hook file can be used for a core. This hook file will load in the dispatcher *before* the class action is called. Here is how to setup a hook file
```php
	// init core
	$core = new \Arc\Core('testcore', 1);
	// set hook file path
	$core->hook_path = PATH_ROOT . '_app/lib/Testcore/hook.php';
	// register core
	\Arc\Server::registerCore($core);
```
The hook file `/_app/lib/Testcore/hook.php` will now be included.
> Hook files are helpful when setting global variables/objects for a specific core

### Global Required Parameters
Global required parameters can be set for each core. Required parameters are parameters that are required in the request in order for the response to succeed.
```php
	// init core
	$core = new \Arc\Core('testcore', 1);
	// set one required param 'id'
	$core->required_params = ['id'];
	// register core
	\Arc\Server::registerCore($core);
```
Now the request parameter `id` will be required for every request called in the `testcore` core. If the required parameter does not exist in the request an `\Exception` is throw.
- todo add link to class level and action level required params

### Log Handler
A `log handler` can be used for each core. A log handler will easily allow logging of API actions and responses. Here is an example
```php
	// init core
	$core = new \Arc\Core('testcore', 1);
	// set log handler
	$core->log_handler =
		function($message, $id, $is_error, $request_str, $ip_addr)
		{
			xap('[1]api_log:add', [
				'ip_addr' => $ip_addr,
				'message' => $message,
				'request' => $request_str,
				'record_id' => $id,
				'is_error' => (int)$is_error,
				'dt_created' => ['NOW()']
			]);
		};
	// register core
	\Arc\Server::registerCore($core);
```
The log handler needs to be a `callable` that invokes a logging event. In this example the log handler will take the response logging data and insert into the database table `api_log` using Xap.

Now that the log handler is set it can be accessed inside the response class. todo - add link

### Templates
Core templates can be used as canned responses, here is an example
```php
	// init core
	$core = new \Arc\Core('testcore', 1);
	// set a core template (for a failed request)
	$core->setTemplate('fail', ['fail' => 1]);
	// set a core callable template (for a update x records)
	$core->setTemplate('affected', function($affected) { 
		return ['updated' => (int)$affected]; });
	// register core
	\Arc\Server::registerCore($core);
```
Now these templates can be easily used from within the response class action. - todo link to example

> todo add setTemplate() using array