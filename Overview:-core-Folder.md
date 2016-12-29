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
'blogPostsTableName' => 'blogposts'
```

This is name of the table where the blog's posts are stored inside the database.

***

```
'blogCommentsTableName' => 'blogcomments'
```

This is name of the table where the blog post's comments are stored inside the database.

##### COOKIE_CONFIG.php

```
$name = 'remember';
```

To access this configuration file use the name 'remember'.

***

```
'cookieName' => 'hash'
```

This is name of the website's cookie.

***

```
'cookieExpiry' => '604800'
```

This is expiration time in seconds for the websites cookie.

##### DB_CONFIG.php

```
$name = 'mysql';
```

To access this configuration file use the name 'mysql'.

***

```
'enabled' => true,
```

This is a toggle for whether or not your website uses a database. If you are not using a database then set it to false;

***

```
'host' => 'localhost',
```

This is the database hostname.

***

```
'username' => 'root',
```

This is the username required to login ito your database.

***

```
'password' => '',
```

This is the password required to login into your database..

***

```
'dbName' => 'PHPWebFramework'
```

This is the name of the database you want to connect to.

##### FORUM_CONFIG.php

```
$name = 'forum';
```

To access this configuration file use the name 'forum'.

***

```
'forumSectionsTableName' => 'forumsections'
```

This is name of the table where the forum's section names are stored inside the database.

***

```
'forumCategoriesTableName' => 'forumcategories'
```

This is name of the table where the forum's categories are stored inside the database.

***

```
'forumQuestionsTableName' => 'forumquestions'
```

This is name of the table where the forum's questions are stored inside the database.

***

```
'forumQuestionCommentsTableName' => 'forumcomments'
```

This is name of the table where the forum's question comment's are stored inside the database.

***

```
'forumQuestionCommentLikesTableName' => 'forumcommentlikes'
```

This is name of the table where the forum's question comment likes are tracked inside the database.

***

```
'forumQuestionLikesTableName' => 'forumquestionlikes'
```

This is name of the table where the forum's question likes are tracked inside the database.

***

```
'forumFavouriteQuestionsTableName' => 'forumfavourites'
```

This is name of the table where the forum question favourites are stored inside the database.


<h2>FILES_TO_INCLUDE.php</h2>

<h2>init.php</h2>

<h2>LIBS_TO_INCLUDE.php</h2>

<h2>misc</h2>