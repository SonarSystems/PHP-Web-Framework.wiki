# DB (Database) Class

This class provides functionality to access and manipulate a database. This class is a singleton, so only one instance can ever exist.

## Contents

1. <a href="#constructor">Constructor</a>
2. <a href="#getinstance">GetInstance</a>
3. <a href="#query">Query</a>
4. <a href="#action">Action</a>
5. <a href="#get">Get</a>
6. <a href="#getlastinsertedid">GetLastInsertedID</a>
7. <a href="#delete">Delete</a>
8. <a href="#insert">Insert</a>
9. <a href="#results">Results</a>
10. <a href="#first">First</a>
11. <a href="#error">Error</a>
12. <a href="#count">Count</a>
13. <a href="#flush">Flush</a>
14. <a href="#backup">Backup</a>
15. <a href="#downloadbackup">DownloadBackup</a>

<h2>Constructor</h2>

This simply constructs the class. Not to be used directly, refer to the <a href="#getinstance">GetInstance</a> method below.

<h2>GetInstance</h2>

This returns the singleton instance of the database class. If it isn't already initialised then it will initialise it, then return it.

### Example Usage:

```
$dbInstance = Sonar\DB::getInstance( );
```

<h2>Query</h2>

This method provides a way to simply query the database using a normal SQL query.

### Usage:

```
$dbInstance->Query( $sql, $params = array( ) );
```

**$sql** is the query to run.<br /><br />
**$params** are any optional parameters for things like conditions.<br /><br />

### Example:

```
$dbInstance->Query( "SELECT * From TableName WHERE id = ?", array( '18' ) );
```

<h2>Action</h2>

This method provides simple and easy to use actions to manipulate the database.

### Usage:

```
$dbInstance->Action( $action, $table, $where = array( ) );
```

**$action** is the action to perform.<br /><br />
**$table** is the table to perform the action on.<br /><br />
**$where** is a condition.<br /><br />

### Example:

```
$dbInstance->Action( "SELECT *", "TableName", array( "id", "=", "3" ) );
```

<h2>Get</h2>

This method provides a simple way to use the select action.

### Usage:

```
$dbInstance->Get( $table, $where );
```

**$table** is the table to retrieve the data from.<br /><br />
**$where** is the condition.<br /><br />

### Example:

```
$dbInstance->Get( "TableName", array( "id", "=", "3" ) );
```

<h2>GetLastInsertedID</h2>

This method retrieves the ID of the last inserted row.

### Usage:

```
$dbInstance->GetLastInsertedID( );
```

<h2>Delete</h2>

This method provides a simple way to delete a row from the database.

### Usage:

```
$dbInstance->Delete( $table, $where );
```

**$table** is the table to delete the row from.<br /><br />
**$where** is the condition.<br /><br />

### Example:

```
$dbInstance->Delete( "TableName", array( "id", "=", "3" ) );
```

<h2>Insert</h2>

This method provides a simple way to insert a row into the database. Multiple rows can be inserted using one call.

### Usage:

```
$dbInstance->Insert( $table, $fields = array( ) );
```

**$table** is the table to insert the row into.<br /><br />
**$fields** are the data to insert.<br /><br />

### Example:

```
$dbInstance->Insert( "TableName", array(
	"username" => "newusername",
    "password" => "newpassword"
) );
```

<h2>Update</h2>

This method provides a simple way to update a row in the database.

### Usage:

```
$dbInstance->Update( $table, $id, $fields );
```

**$table** is the table where the row is to update.<br /><br />
**$id** is the unique ID of the row to update.<br /><br />
**$fields** is the data to update/replace.<br /><br />

### Example:

```
$dbInstance->Update( "TableName", 3, array(
    "username" => "newusername",
    "password" => "newpassword"
) );
```

<h2>Results</h2>

This method returns the results of the last successful query which includes all the other methods other than Query which has retrieved data from the database.

### Usage:

```
$dbInstance->Results( );
```

<h2>First</h2>

This method returns the first result from the results.

### Usage:

```
$dbInstance->First( );
```

<h2>Error</h2>

This method returns whether or not an error has occured. It returns true or false.

### Usage:

```
$dbInstance->Error( );
```

<h2>Count</h2>

This method returns a count of the number of results returned from the previous successful query which includes all the other methods other than Query which has retrieved data from the database.

### Usage:

```
$dbInstance->Count( );
```

<h2>Flush</h2>

This method removes the previous database instances result.

### Usage:

```
$dbInstance->Flush( );
```

<h2>Backup</h2>

This method backs up the entire database into a file that is placed inside of the public directory.

### Usage:

```
$dbInstance->Backup( $saveLocation );
```

**$saveLocation** is the location and filename the database backup should be saved to (relative to the public directory).<br /><br />

### Example:

```
$dbInstance->Backup( "Location/Filename");
```

<h2>DownloadBackup</h2>

This method downloads the database backup.

### Usage:

```
$dbInstance->DatabaseBackup( $location );
```

**$location** is the location and filename of the backup to download (relative to the public directory).<br /><br />

### Example:

```
$dbInstance->DatabaseBackup( "Location/Filename");
```