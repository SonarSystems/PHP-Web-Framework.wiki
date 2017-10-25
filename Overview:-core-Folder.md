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

#### BLOG_CONFIG.php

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

#### COOKIE_CONFIG.php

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

#### DB_CONFIG.php

```
$name = 'mysql';
```

To access this configuration file use the name 'mysql'.

***

```
'enabled' => true,
```

This is a toggle for whether or not your website uses a database. If you are not using a database then set it to false.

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

This is the password required to login into your database.

***

```
'dbName' => 'PHPWebFramework'
```

This is the name of the database you want to connect to.

#### EMAIL_CONFIG.php

```
$name = 'email';
```

To access this configuration file use the name 'email'.

***

```
'enabled' => true,
```

This is a toggle for whether or not your website uses the email system (which uses PHPMailer). If you are not using the email system then set it to false.

#### FORUM_CONFIG.php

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

#### META_CONFIG.php

This file contains all the websites meta tag information.

***

```
$name = 'meta';
```

To access this configuration file use the name 'meta'.

***

```
'charset' => 'UTF-8'
```

This is the character set of the website.

***

```
'author' => 'Author Name'
```

This is name of the website's author.

***

```
'description' => 'Description Of This Website'
```

This is website's description.

***

```
'keywords' => array(
    '1',
    '2',
    '3',
    '4',
    '5'
)
```

These are the keywords of the website to help SEO.

#### SECURITY_CONFIG.php

This file is designed to include several different security configurations.

***

```
$name = 'security';
```

To access this configuration file use the name 'security'.

***

```
'GooglereCAPTCHA' => array(
    'sitekey' => 'insertSiteKeyHere',
    'secretkey' => 'insertSecretKeyHere'
)
```

These are credentials for Google's ReCAPTCHA plugin.

#### SESSION_CONFIG.php

```
$name = 'session';
```

To access this configuration file use the name 'session'.

***

```
'sessionName' => 'user'
```

This is the PHP session name for the user.

***

```
'tokenName' => 'token'
```

This is the token name for the user.

#### SOCIAL_CONFIG.php

```
$name = 'social';
```

To access this configuration file use the name 'social'.

***

```
'tableNames' => array(
    'google' => 'google_users',
    'facebook' => 'facebook_users'
)
```

These are the table names for where the users social login details will be stored inside the database.

***

```
'isEnabled' => array(
    'hybridAuth' => true,
    'google' => true,
    'facebook' => true
)
```

These are toggles for the different social logins your website uses and the overall social library.

***

```
'keys' => array(
    'google' => array(
        'id' => "",
        'secret' => ""
    ),
    'facebook' => array(
        'id' => "",
        'secret' => ""
    )
)
```

These are the credentials for the social logins.

#### USERS_CONFIG.php

```
$name = 'users';
```

To access this configuration file use the name 'users'.

***

```
'usersTableName' => 'users'
```

This is name of the table where the users's details are stored inside the database.

***

```
'usersSessionsTableName' => 'users_sessions'
```

This is name of the table where the users's login sessions are stored inside the database.

***

```
'usersResetPasswordTableName' => 'users_password_reset'
```

This is name of the table where the users's reset attempts are stored inside the database.

***

```
'userPrivilegesTableName' => 'userprivileges'
```

This is name of the table where the users's privilege id's are stored inside the database.

***

```
'passwordResetExpiration' => 60 * 60 * 24 * 2
```

This is the amount of time the reset password email link is valid for. To have no limit set it to 0.

#### WEBSITE_CONFIG.php

```
$name = 'website';
```

To access this configuration file use the name 'website'.

***

```
'debug' => true
```

This is a toggle for debug mode, should be disabled when releasing the website to the public/client base.

***

```
'version' => '1'
```

This is the website's version and is recommended to be updated with every new/updated website release.

***

```
'title' => 'Awesome Site Title'
```

This is the website title that appears as the tab name in a web browser.

***

```
'contactEmailAddress' => 'contact@domain.com'
```

This is a default contact email that can be easily updated and used throughout your website.

***

```
'contactName' => 'Name'
```

This is a default contact name that can be easily updated and used throughout your website, usually used in conjunction with the 'contactEmailAddress'.

***

```
'root' => dirname( $_SERVER["SCRIPT_NAME"] )
```

This is the websites root which is calculated dynamically and **shouldn't be changed**.

***

```
'domainName' => $_SERVER['HTTP_HOST']
```

This is the webites domain name which is dynamically calculated and **shouldn't be changed**.

***

```
'isAMPEnabled' => false
```

This enables Google AMP for your website.


<h2>FILES_TO_INCLUDE.php</h2>

This file allows you to include any CSS and JavaScript files you have created yourself and added to public/css and   public/js respectively.

***

### CSS Files

```
$CSS_INTERNAL_FILES = array
(
    array( "index", "1" )
);
```

This code includes a CSS file onto all of the pages/views called index.css.

**Do no put the .css extension, it is automatically added.**

The number **1** refers to the version number, increasing/changing this will force browsers to reload the file helping prevent caching problems.

### Adding An Extra CSS File Example

If I wanted to include a file called **helloWorld.css** with a version number of 66, the above code will now look like this.

```
$CSS_INTERNAL_FILES = array
(
    array( "index", "1" ),
    array( "helloWorld", "66" )
);
```

***

### JavaScript Files

```
$JS_INTERNAL_FILES = array
(
    array( "index", "1" )
);
```

This code includes a JavaScript file onto all of the pages/views called index.js.

**Do no put the .js extension, it is automatically added.**

The number **1** refers to the version number, increasing/changing this will force browsers to reload the file helping prevent caching problems.

### Adding An Extra JavaScript File Example

If I wanted to include a file called **helloWorld.js** with a version number of 66, the above code will now look like this.

```
$JS_INTERNAL_FILES = array
(
    array( "index", "1" ),
    array( "helloWorld", "23" )
);
```

<h2>init.php</h2>

This file is used to setup the framework, there is no need to modify any code within here to use the framework.

<h2>LIBS_TO_INCLUDE.php</h2>

This file allows the inclusion of internally and externally hosted CSS and JavaScript libraries such as Bootstrap. The reason you would want to use this file instead of FILES_TO_INCLUDE.php for internal files is that it allows more flexibility for information such as element attributes like integrity for example.

This file also includes built in libraries which can easily be enabled.

### CSS Files

To include an external CSS library add it to the following code:

```
$CSS_CDN_LIBS = array
(
    
);
```

If you wanted to add the following Bootstrap CSS file <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous" />, the above code will look like this:

```
$CSS_CDN_LIBS = array
(
    '<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.min.css" integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous" />'
);
```

***

To include an internal CSS library add it to the following code:

```
$CSS_LOCAL_LIBS = array
(
    
);
```

If you wanted to add the following Bootstrap CSS file <link rel="stylesheet" href="css/bootstrap.min.css" integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous" />, the above code will look like this:

```
$CSS_LOCAL_LIBS = array
(
    '<link rel="stylesheet" href="css/bootstrap.min.css" integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous" />'
);
```

***

### JavaScript Files

To include an external JavaScript library add it to the following code:

```
$JS_CDN_LIBS = array
(
    
);
```

If you wanted to add the following Bootstrap JavaScript file <script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js" integrity="sha384-Tc5IQib027qvyjSMfHjOMaLkfuWVxZxUPnCJA7l2mCWNIpG9mGCD8wGNIcPD7Txa" crossorigin="anonymous"></script>, the above code will look like this:

```
$JS_CDN_LIBS = array
(
    '<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/js/bootstrap.min.js" integrity="sha384-Tc5IQib027qvyjSMfHjOMaLkfuWVxZxUPnCJA7l2mCWNIpG9mGCD8wGNIcPD7Txa" crossorigin="anonymous"></script>'
);
```

***

To include an internal JavaScript library add it to the following code:

```
$JS_LOCAL_LIBS = array
(
    
);
```

If you wanted to add the following Bootstrap JavaScript file <script src="js/bootstrap.min.js" integrity="sha384-Tc5IQib027qvyjSMfHjOMaLkfuWVxZxUPnCJA7l2mCWNIpG9mGCD8wGNIcPD7Txa" crossorigin="anonymous"></script>, the above code will look like this:

```
$JS_LOCAL_LIBS = array
(
    '<script src="js/bootstrap.min.js" integrity="sha384-Tc5IQib027qvyjSMfHjOMaLkfuWVxZxUPnCJA7l2mCWNIpG9mGCD8wGNIcPD7Txa" crossorigin="anonymous"></script>'
);
```

***

### Built In Libraries

This framework has several built in libraries which maybe hosted locally or externally via a CDN, these can be enabled very easily at anytime. Below is an example of the array of built in libraries that can be enabled:

```
$LIBS_BUILT_IN = array
(
    array( "jQuery-V3-1-0", 0 ),
    array( "jQuery-V2-2-4", 0 ),
    array( "jQuery-V1-12-4", 0 ),
    
    array( "Bootstrap-V3-3-7", 0 ),
    
    array( "Skeleton-V2-0-4", 0 ),
    
    array( "Foundation-V6-2-3", 0 ),
    
    array( "W3.CSS", 0 ),
    
    array( "Materialize-V0-97-7", 0 )
);
```

To enable a library, simply change the 0 next to it, to a 1. For example if you wanted to enable **W3.CSS**, the above code will now look like this:

```
$LIBS_BUILT_IN = array
(
    array( "jQuery-V3-1-0", 0 ),
    array( "jQuery-V2-2-4", 0 ),
    array( "jQuery-V1-12-4", 0 ),
    
    array( "Bootstrap-V3-3-7", 0 ),
    
    array( "Skeleton-V2-0-4", 0 ),
    
    array( "Foundation-V6-2-3", 0 ),
    
    array( "W3.CSS", 1 ),
    
    array( "Materialize-V0-97-7", 0 )
);
```

<h2>misc</h2>

This folder contains the following files:

### BUILT_IN_LIBS.php

This is all the files that the built in libraries from the LIBS_TO_INCLUDE.php file requires. There is no need to modify this unless you are adding a new built in library.