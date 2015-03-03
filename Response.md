# Arc / Response
### Response Types
Creating a response class and action is simple. There are two types of request/response structures, one is `/core/class/action` and the other is `/core/group/class/action`.

- The **first request type** `/core/class/action` will require the response class file `_app/lib/Core/Class.php` and class `\Core\Class`.
- The **second request type** `/core/group/class/action` will require the response class file `_app/lib/Core/Group/Class.php` and class `\Core\Group\Class`.

Use whatever request/response structure is best for your API server and system architecture.

-todo add notice/link about route naming formats/filters

### Creating a Response
Here is an example of how to create a response class for the request `/testcore/item/get/id:5`. Create the file `_app/lib/Testcore/Item.php` and add the following code
```php
<?php
namespace Testcore;

class Item extends \Arc\Response
{
	/**
	 * @field id
	 */
	public function get()
	{
		// example data (this should be a data source)
		$data = [1 => 'item 1', 2 => 'item 2', 3 => 'item 3'];

		// check if record exists for param 'id'
		if(isset($data[$this->id]))
		{
			// record exists, return record name
			$this->data('name', $data[$this->id]);
		}
		else
		{
			// record does not exist, return fail message
			$this->data('fail', 'not found');
		}
	}
}
```
First, in the comment block above the action (method) `get()` the annotation `@field id` is set to define a *required parameter*. If a required parameter is defined and not used in the request an error will occur.

Next, the `id` param is used to look up data. If the data exists it is returned, and if not a fail message is returned.

> A response class *must* extend `\Arc\Response`, otherwise an `\Exception` is thrown

### Initialize Response Class Method
When needed, a response class can be initialize using the `__init()` method, for example:
```php
<?php
namespace Testcore;

class Item extends \Arc\Response
{
	/**
	 * Initialize
	 */
	public function __init()
	{
		// setup for all class actions
		// set class required params
		$this->getCore()->required_params = ['id'];
		// set class templates
		$this->getCore()->setTemplate('mytpl', 'some data');
	}

	public function get()
	{
		// code here
	}
}
```
The `__init()` method simply allows pre-action initialization.

### Response Data
Response data is set using the `data()` method from inside a class action (method), for example:
```php
$this->data('my-key', 'my-value');
// or when using array as value
$this->data('my-key', ['val1', 'val2']);
```
Or by using an array of keys/values:
```php
$this->data([
	'my-key' => 'my-value',
	'next-key' => 'next-value'
]);
// and supports multidimensional arrays
$this->data([
	'my-data' => [
		'k1' => 'v1', 
		'k2' => 'v2'
	]
]);
```