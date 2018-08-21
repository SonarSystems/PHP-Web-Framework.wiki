# User Class

This class provides a user system.

This class extends the **__Error** class which provides an easy to use error system.

## Contents

1. <a href="#constructor">Constructor</a>
2. <a href="#update">Update</a>
3. <a href="#create">Create</a>
4. <a href="#find">Find</a>
5. <a href="#findusingemail">FindUsingEmail</a>
6. <a href="#verifypassword">VerifyPassword</a>
7. <a href="#login">Login</a>
8. <a href="#verifyactivationcode">VerifyActivationCode</a>
9. <a href="#verifyresetcode">VerifyResetCode</a>
10. <a href="#isactivated">IsActivated</a>
11. <a href="#activateuser">ActivateUser</a>
12. <a href="#exists">Exists</a>
13. <a href="#logout">Logout</a>
14. <a href="#data">Data</a>
15. <a href="#isloggedin">IsLoggedIn</a>
16. <a href="#isonlysociallyloggedin">IsOnlySociallyLoggedIn</a>
17. <a href="#checkpasswordsaltexists">CheckPasswordSaltExists</a>
18. <a href="#createpasswordresetsalt">CreatePasswordResetSalt</a>
19. <a href="#clearpasswordresettable">ClearPasswordResetTable</a>
20. <a href="#sociallogin">SocialLogin</a>
21. <a href="#hybridauth">HybridAuth</a>
22. <a href="#isadmin">IsAdmin</a>
23. <a href="#verifypasswordresettime">VerifyPasswordResetTime</a>


<h2>Constructor</h2>

This simply constructs the class.

### Example Usage:

```
$user = new Sonar\User( $user = null );
```

**$user** is an optional user to search for.<br /><br />

<h2>Update</h2>

This method updates the user's details in the database.

### Usage

```
$user->Update( $fields = array( ), $id = null );
```

**$fields** are the fields to update.<br /><br />
**$id** is an optional id of a user to update if you don't want to update the user which is logged in.<br /><br />

### Example

```
$user->update( array(
	"fieldToUpdate" => $DataToUpdateItWith,
	"anotherFieldToUpdate" => $MoreDataToUpdateItWith
) );
```

<h2>Create</h2>

This method updates the user's details in the database.

### Usage

```
$user->Create( $fields = array( ) );
```

**$fields** is the data to create the user with.<br /><br />

### Example

```
$user->create( array(
    "privilege" => 'user',
    "username" => $username,
    "password" => password_hash( $password, PASSWORD_DEFAULT ),
    "email_address" => $emailAddress,
    "salt" => $salt,
    "joined" => time( )
) );
```

<h2>Find</h2>

This method find's a user and retrieves their details.

### Usage

```
$user->Find( $user = null );
```

**$user** is the id, username or email address to find a user by.<br /><br />

<h2>FindUsingEmail</h2>

This method find's a user based on their email address.

### Usage

```
$user->FindUsingEmail( $email = null );
```

**$email** is the email address to find a user by.<br /><br />

<h2>VerifyPassword</h2>

This method check's if the password matches the user's password.

### Usage

```
$user->VerifyPassword( $passwordToVerify );
```

**$passwordToVerify** is the password to verify against the user that has already been retrieved.<br /><br />

<h2>Login</h2>

This method logs the user in.

### Usage

```
$user->Login( $username = null, $password = null, $remember = false );
```

**$username** is the username of the user.<br /><br />
**$password** is the password of the user.<br /><br />
**$remember** is whether or not the user should be remembered, by default it is set to false.<br /><br />

<h2>VerifyActivationCode</h2>

This method checks if the activation code matches the one in the database.

### Usage

```
$user->VerifyActivationCode( $user, $code );
```

**$user** is the id, username or email address of the user to verify.<br /><br />
**$code** is the activate code.<br /><br />

<h2>VerifyResetCode</h2>

This method checks if the password reset code matches the one in the database.

### Usage

```
$user->VerifyResetCode( $user, $code );
```

**$user** is the id, username or email address of the user to verify.<br /><br />
**$code** is the activate code.<br /><br />

<h2>IsActivated</h2>

This method checks if the user is activated.

### Usage

```
$user->IsActivated( $user = null );
```

**$user** is the id, username or email address of the user to check.<br /><br />

<h2>ActivateUser</h2>

This method activates a user.

### Usage

```
$user->ActivateUser( $user );
```

**$user** is the id, username or email address of the user to activate.<br /><br />

<h2>Exists</h2>

This method checks if a user exists.

### Usage

```
$user->Exists( );
```

<h2>Logout</h2>

This method logs the user out.

### Usage

```
$user->Logout( );
```

<h2>Data</h2>

This method returns the users details.

### Usage

```
$user->Data( );
```

<h2>IsLoggedIn</h2>

This method checks if the user is already logged in.

### Usage

```
$user->IsUserLoggedIn( $checkSocial = true );
```

<h2>IsOnlySociallyLoggedIn</h2>

This method checks if the user is has only logged in using social media.

### Usage

```
$user->IsOnlySociallyLoggedIn( $checkSocial = true );
```

**$checkSocial** to check social accounts as well, optional and is set to true by default.<br /><br />

<h2>CheckPasswordSaltExists</h2>

This method checks if the user password reset salt exists.

### Usage

```
$user->CheckPasswordSaltExists( $username );
```

**$username** is the username to check.<br /><br />

<h2>CreatePasswordResetSalt</h2>

This method creates a password reset salt.

### Usage

```
$user->CreatePasswordResetSalt( $username, $salt );
```

**$username** is the username to create a reset password salt for.<br /><br />
**$salt** is the salt.<br /><br />

<h2>ClearPasswordResetTable</h2>

This method removes the reset password row for a user.

### Usage

```
$user->ClearPasswordResetTable( $username );
```

**$username** is the username to clear the password reset for.<br /><br />

<h2>SocialLogin</h2>

This method logs the user in using social media.

### Usage

```
$user->SocialLogin( $id, $emailAddress, $serviceName );
```

**$id** is the id of the user to login.<br /><br />
**$emailAddress** is the email address of the user to login.<br /><br />
**$serviceName** is the social media service used.<br /><br />

### Example

```
$user->SocialLogin( 1, "example@example.com, "Google" );
```

<h2>HybridAuth</h2>

This method returns the hybrid auth plugin.

### Usage

```
$user->HybridAuth( );
```

<h2>IsAdmin</h2>

This method checks if a user is an admin.

### Usage

```
$user->IsAdmin( $username );
```

**$username** is the username of the user to check.<br /><br />

<h2>VerifyPasswordResetTime</h2>

This method checks the user is resetting their password within the designated time set in the users config.

### Usage

```
$user->VerifyPasswordResetTime( $user );
```

**$user** is the username of the user to check.<br /><br />