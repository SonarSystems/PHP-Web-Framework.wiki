# core Folder

## Contents

1. <a href="#__configs">__CONFIGS</a>
2. <a href="#files_to_includephp">FILES_TO_INCLUDE.php</a>
3. <a href="#initphp">init.php</a>
4. <a href="#libs_to_includephp">LIBS_TO_INCLUDE.php</a>
5. <a href="#misc">misc</a>

<h2>__CONFIGS</h2>

This folder contains the websites configuration profiles.

### Creating A New Config

#### Example Config

```
<?php

$name = 'exampleConfig';

$array = array(
    'exampleData1' => 'Hello',
    'exampleData2' => 'World'
);
```

Name is used to access a particular config file. The array stores the configurations,'exampleData1' would return the data 'Hello'.

Configuration usage is explained inside the Config class section of the wiki.

##### BLOG_CONFIG.php

```
$name = 'blog';
```

To access this configuration file use the name 'blog'.

***

```
'blogPostsTableName' => 'blogposts',
```

This is name of the table where the blog's posts are stored inside the database.

***

```
'blogCommentsTableName' => 'blogcomments',
```

This is name of the table where the blog post's comments are stored inside the database.

***

<h2>FILES_TO_INCLUDE.php</h2>

<h2>init.php</h2>

<h2>LIBS_TO_INCLUDE.php</h2>

<h2>misc</h2>