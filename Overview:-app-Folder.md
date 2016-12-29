# app Folder

## Contents

1. <a href="#controllers">controllers</a>
2. <a href="#core">core</a>
3. <a href="#init_php">init.php</a>
4. <a href="#models">models</a>
5. <a href="#views">views</a>

<h2 id="controllers">controllers</h2>

Controllers provides the page that the user is viewing based on the URL using a routing system instead of a .php like system.

Before the user can visit the website at least one class is required. By default the class it tries to point to is **home** but can be overridden from core/App.php.

### Class Example

```
<?php

namespace SonarApp;

class Home extends Controller
{
	public function index( )
	{
		$this->view( "home/index" );
	}

	public function contact( )
	{
		$this->view( "home/contact" );
	}

	public function account( )
	{
		$this->view( "home/user/account" );
	}

	public function profile( $userid = "" )
	{
		$model = $this->model( "UserProfile" );
		$model->userid = $userid;
                		
		$this->view( "home/profile", ["userid" => $model->userid] );        
	}

	public function resetpassword( $code = "", $username = "" )
	{
		$model = $this->model( "ResetPassword" );
		$model->resetCode = $code;
		$model->username = $username;
                		
		$this->view( "home/user/resetpassword", ["code" => $model->resetCode, "username" => $model->username] );        
	}
}
```

### Class Example Explained

```
namespace SonarApp;
```

**You must use the SonarApp namespace for all controllers.**

***

```
class Home extends Controller
```

The Class name must be the same as the file name without the .php extension and must extend the frameworks Controller class.

***

```
public function index( )
{
	$this->view( "home/index" );
}
```

This is the default page the user will be shown when visiting this controller.

***

```
public function contact( )
{
	$this->view( "home/contact" );
}
```

This is an example of a separate URL method.

**Example URL To Invoke Contact method**
The user would have to visit http://www.website.com/home/contact to invoke this method.

***

```
public function profile( $userid = "" )
{
	$model = $this->model( "UserProfile" );
	$model->userid = $userid;
                		
	$this->view( "home/profile", ["userid" => $model->userid] );        
}
```

This is an example of catching/handling GET parameters from the URL. This method would have a single parameter which would be passed into a model that would handle the variable to be used with the view that this method points to.

```
$model = $this->model( "UserProfile" );
```

This line is the model that would be stored inside the model folder which will handle GET input.

***

```
public function resetpassword( $code = "", $username = "" )
{
	$model = $this->model( "ResetPassword" );
	$model->resetCode = $code;
	$model->username = $username;
                		
	$this->view( "home/user/resetpassword", ["code" => $model->resetCode, "username" => $model->username] );        
}
```

This is a similar example to the previous one but catches/handles multiple GET parameters from the URL.

<h2 id="core">core</h2>

### app.php

app.php handles the URL the user visits and the routing behind it to provide the requested view(page).

There is no need to modify this file. But you can easily override some variables to replace the default controller and method(view) that is used if none are provided, or if the provided controller or method(view) are invalid.

***

If you want to change the default controller then change these 2 variables:

```
protected $controller = "home";
protected $controllerWithNamespace = "SonarApp\home";
```

**Example:**

If you want the default controller to be 'awesome' then the above code will look like:

```
protected $controller = "awesome";
protected $controllerWithNamespace = "SonarApp\awesome";
```

***

If you want to change the default view(page) then change this variables:

```
protected $method = "index";
```

**Example:**

If you want the default view to be 'MyView' then the above code will look like:

```
protected $method = "MyView";
```

<h2 id="init_php">init.php</h2>

This file includes the code from the core folder and is used within the index.php file inside of the public directory.

<h2 id="models">models</h2>

Models allow the usage of GET variables from the URL.

### Model Example

```
<?php

namespace SonarApp;

class ResetPassword
{
	public $resetCode = null;
	public $username = null;
}
```

The Model class name needs to be the same as the file name (minus the .php postfix) which in turn is the same as the Model called from the controller.

The variables inside should be named the same as the variables passed through to the Model from the controller. By default they should be assigned null but a specific default value can be used.

<h2 id="views">views</h2>

A view is the page the user would see. The name and path should be the same as the name and path used within the controller but with the postfix .php.

All views will automatically include the HEADER and FOOTER element pages.