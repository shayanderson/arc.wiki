# Arc / Getting Started
### System Requirements
Arc requires a server running PHP 5.5.0 or higher.

### Installation
[Clone](https://github.com/shayanderson/arc.git), [checkout](https://github.com/shayanderson/arc) or [download](https://github.com/shayanderson/arc/archive/master.zip) and copy the Arc source files into your project directory.

**For Apache installs:** Make sure the `/.htaccess` file is allowed in Apache configuration file and is working properly.

**For Nginx installs:** Use the `/nginx.conf` file and modify as needed.

After the installation you should be able to test ping the new server using the URL `http://[your server]/testcore/test/ping`

### Example Response Class ##
The following is an example of how to setup a simple response class using Arc.

First, setup a single core API server setup in `/index.php`
```php
<?php
// set paths
define('PATH_ROOT', __DIR__ . '/');
define('PATH_LIB', PATH_ROOT . '_app/lib/'); // where cores are located

// include autoloader
require_once PATH_ROOT . '_app/vendor/Arc/com.php';

// setup class autoloading
autoload([PATH_ROOT . '_app/vendor', PATH_LIB]);

// include Xap bootstrap (if using database connection(s))
require_once PATH_ROOT . '_app/com/xap.bootstrap.php';

try
{
	// init core 'mycore'
	$core = new \Arc\Core('mycore', /* Xap database connection ID */ 1);

	// register core
	\Arc\Server::registerCore($core);

	// run dispatcher
	\Arc\Server::dispatch(new \Arc\Route($_SERVER['REQUEST_URI']));
}
catch(\Exception $ex)
{
	// set error data
	$error = ['error' => $ex->getMessage()];

	// write error response
	(new \Arc\Writer\Json())->prepare($error)->write();
}
```
Next, setup a response for the request `/mycore/item/get/title/id:5`

To do this create the response class file `/_app/lib/Test/Item/Get.php` and add the following code:
```php
<?php
namespace Test\Item;

class Get extends \Arc\Response
{
	/**
	 * @field id
	 */
	public function title()
	{
		// query database for record
		$item = $this->db('items(title)/first WHERE id = ?', [$this->id]);

		if($item) // record found
		{
			$this->data('title', $item->title);
		}
		else // no record found
		{
			$this->data('fail', 'Title not found');
		}
	}
}
```
An example response when the item exists would be:
```html
{"title":"My Test Item"}
```
-todo add link to Xap setup/intro