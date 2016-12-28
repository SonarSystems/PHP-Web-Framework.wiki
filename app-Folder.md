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
}
```

<h2 id="core">core</h2>

<h2 id="init_php">init.php</h2>

<h2 id="models">models</h2>

<h2 id="views">views</h2>