# Notifications Class

This class provides a notification system.

This class extends the **__Error** class which provides an easy to use error system.

## Contents

1. <a href="#constructor">Constructor</a>
2. <a href="#create">Create</a>
3. <a href="#getall">GetAll</a>
4. <a href="#getallforuser">GetAllForUser</a>
5. <a href="#getallforusersignedin">GetAllForUserSignedIn</a>
6. <a href="#getallforuserandtype">GetAllForUserAndType</a>
7. <a href="#getallforusersignedinandtype">GetAllForUserSignedInAndType</a>
8. <a href="#markallasviewedforuser">MarkAllAsViewedForUser</a>
9. <a href="#unmarkallasviewedforuser">UnmarkAllAsViewedForUser</a>
10. <a href="#markallasopenedforuser">MarkAllAsOpenedForUser</a>
11. <a href="#unmarkallasopenedforuser">UnmarkAllAsOpenedForUser</a>
12. <a href="#markasviewed">MarkAsViewed</a>
13. <a href="#unmarkasviewed">UnmarkAsViewed</a>
14. <a href="#markasopened">MarkAsOpened</a>
15. <a href="#unmarkasopened">UnmarkAsOpened</a>


<h2>Constructor</h2>

This simply constructs the class.

### Example Usage:

```
$notification = new Sonar\Notifications( $notificationsTableName, $notificationTypesTableName );
```

**$notificationsTableName** is the table to store the notifications.<br /><br />
**$notificationTypesTableName** is the table where the valid notification types are stored.<br /><br />

<h2>Create</h2>

This method creates/inserts a notification into the database.

### Usage

```
$notification->Create( $type, $userid, $title );
```

**$type** is the type of notification being inserted.<br /><br />
**$userid** the id of the user that the notification applies to.<br /><br />
**$title** the title of the notification.<br /><br />

### Example

```
$notification->Create( "like", 10, "Hello this is awesome" );
```

This method returns true or false to indicate if the notification was successfully inserted into the database.

<h2>GetAll</h2>

This method gets all notifications from the database.

### Usage

```
$notification->GetAll( $order = "asc", $forceLoad = true );
```

**$order** is an optional parameter to change the order of the notification based on timestamp. Pass in either "asc" (ascending order) or "desc" (descending order).<br /><br />
**$forceLoad** is an optional parameter which is true by default. It sets whether or not the notifications should be freshly loaded from the database.<br /><br />

### Example

```
$notification->GetAll( "desc", true );
```

This method returns the notifications as a simple array of arrays.

<h2>GetAllForUser</h2>

This method gets all notifications for a particular user from the database.

### Usage

```
$notification->GetAllForUser( $userid, $order = "asc", $forceLoad = true );
```

**$userid** is the id of the user to get notifications for.<br /><br />
**$order** is an optional parameter to change the order of the notification based on timestamp. Pass in either "asc" (ascending order) or "desc" (descending order).<br /><br />
**$forceLoad** is an optional parameter which is true by default. It sets whether or not the notifications should be freshly loaded from the database.<br /><br />

### Example

```
$notification->GetAllForUser( 8, "desc", true );
```

This method returns the notifications as a simple array of arrays.

<h2>GetAllForUserSignedIn</h2>

This method gets all notifications for the user that is signed in from the database.

### Usage

```
$notification->GetAllForUserSignedIn( $order = "asc", $forceLoad = true );
```

**$order** is an optional parameter to change the order of the notification based on timestamp. Pass in either "asc" (ascending order) or "desc" (descending order).<br /><br />
**$forceLoad** is an optional parameter which is true by default. It sets whether or not the notifications should be freshly loaded from the database.<br /><br />

### Example

```
$notification->GetAllForUserSignedIn( "desc", true );
```

This method returns the notifications as a simple array of arrays.

<h2>GetAllForType</h2>

This method gets all notifications of a particular type from the database.

### Usage

```
$notification->GetAllForType( $notificationType, $order = "asc", $forceLoad = true );
```

**$notificationType** is the type of notification that you want to get all notification of.<br /><br />
**$order** is an optional parameter to change the order of the notification based on timestamp. Pass in either "asc" (ascending order) or "desc" (descending order).<br /><br />
**$forceLoad** is an optional parameter which is true by default. It sets whether or not the notifications should be freshly loaded from the database.<br /><br />

### Example

```
$notification->GetAllForType( "response", "desc", true );
```

This method returns the notifications as a simple array of arrays.

<h2>GetAllForUserAndType</h2>

This method gets all notifications of a particular type for a specific user from the database.

### Usage

```
$notification->GetAllForUserAndType( $userid, $notificationType, $order = "asc", $forceLoad = true );
```

**$userid** is the id of the user to get notifications for.<br /><br />
**$notificationType** is the type of notification that you want to get all notification of.<br /><br />
**$order** is an optional parameter to change the order of the notification based on timestamp. Pass in either "asc" (ascending order) or "desc" (descending order).<br /><br />
**$forceLoad** is an optional parameter which is true by default. It sets whether or not the notifications should be freshly loaded from the database.<br /><br />

### Example

```
$notification->GetAllForUserAndType( 8, "response", "desc", true );
```

This method returns the notifications as a simple array of arrays.

<h2>GetAllForUserSignedInAndType</h2>

This method gets all notifications of a particular type for the user that is signed in from the database.

### Usage

```
$notification->GetAllForUserSignedInAndType( $notificationType, $order = "asc", $forceLoad = true );
```

**$notificationType** is the type of notification that you want to get all notification of.<br /><br />
**$order** is an optional parameter to change the order of the notification based on timestamp. Pass in either "asc" (ascending order) or "desc" (descending order).<br /><br />
**$forceLoad** is an optional parameter which is true by default. It sets whether or not the notifications should be freshly loaded from the database.<br /><br />

### Example

```
$notification->GetAllForUserSignedInAndType( "response", "desc", true );
```

This method returns the notifications as a simple array of arrays.

<h2>MarkAllAsViewedForUser</h2>

This method marks all notifications for a specific user as viewed.

### Usage

```
$notification->MarkAllAsViewedForUser( $userid );
```

**$userid** is the id of the user to mark all notifications as viewed.<br /><br />

### Example

```
$notification->MarkAllAsViewedForUser( 4 );
```

<h2>UnmarkAllAsViewedForUser</h2>

This method marks all notifications for a specific user as not viewed.

### Usage

```
$notification->UnmarkAllAsViewedForUser( $userid );
```

**$userid** is the id of the user to mark all notifications as not viewed.<br /><br />

### Example

```
$notification->UnmarkAllAsViewedForUser( 4 );
```

<h2>MarkAllAsOpenedForUser</h2>

This method marks all notifications for a specific user as opened.

### Usage

```
$notification->MarkAllAsOpenedForUser( $userid );
```

**$userid** is the id of the user to mark all notifications as opened.<br /><br />

### Example

```
$notification->MarkAllAsOpenedForUser( 4 );
```

<h2>UnmarkAllAsOpenedForUser</h2>

This method marks all notifications for a specific user as not opened.

### Usage

```
$notification->UnmarkAllAsOpenedForUser( $userid );
```

**$userid** is the id of the user to mark all notifications as not opened.<br /><br />

### Example

```
$notification->UnmarkAllAsOpenedForUser( 4 );
```

<h2>MarkAsViewed</h2>

This method marks a specific notification as viewed.

### Usage

```
$notification->MarkAsViewed( $notificationid );
```

**$notificationid** is the id of the notification to mark as viewed.<br /><br />

### Example

```
$notification->MarkAsViewed( 4 );
```

<h2>UnmarkAsViewed</h2>

This method marks a specific notification as not viewed.

### Usage

```
$notification->UnmarkAsViewed( $notificationid );
```

**$notificationid** is the id of the notification to mark as not viewed.<br /><br />

### Example

```
$notification->UnmarkAsViewed( 4 );
```

<h2>MarkAsOpened</h2>

This method marks a specific notification as opened.

### Usage

```
$notification->MarkAsOpened( $notificationid );
```

**$notificationid** is the id of the notification to mark as opened.<br /><br />

### Example

```
$notification->MarkAsOpened( 4 );
```

<h2>UnmarkAsOpened</h2>

This method marks a specific notification as not opened.

### Usage

```
$notification->UnmarkAsOpened( $notificationid );
```

**$notificationid** is the id of the notification to mark as not opened.<br /><br />

### Example

```
$notification->UnmarkAsOpened( 4 );
```