# Validate Class

This class provides a validation system for data.

This class extends the **__Error** class which provides an easy to use error system.

## Contents

1. <a href="#constructor">Constructor</a>
2. <a href="#check">Check</a>
3. <a href="#minimum">Minimum</a>
4. <a href="#maximum">Maximum</a>
5. <a href="#matches">Matches</a>
6. <a href="#unique">Unique</a>
7. <a href="#exists">Exists</a>
8. <a href="#email">Email</a>
9. <a href="#url">URL</a>
10. <a href="#numeric">numeric</a>

<h2>Constructor</h2>

This simply constructs the class.

### Example Usage:

```
$validation = new Sonar\Validate( );
```

<h2>Check</h2>

This method validates a set of data based on certain conditions.

### Usage

```
$validation->Check( $source, $items = array( ), $errorNames = array( ) );
```

**$source** is the source of the data to validate.<br /><br />
**$items** are the conditions along with names for each piece of data.<br /><br />
**$items** names of the data for error handling.<br /><br />

### Example

```
$validation->check( $_POST, array(
    "username" => array(
        "required" => true,
        "min" => 4
    ),
    "password" => array(
        "required" => true
    )
), array(
    "Username",
    "Password"
) );
```

### Different Conditions For $items array

"required" => true/false
"min" => 5
"max" => 56
"matches" => "username"
"unique" => "tableName"
"exists" => "tableName"
"email" => true/false
"url" => true/false
"numeric" => true/false

<h2>Minimum</h2>

This method checks the minimum length.

### Usage

```
$validation->Min( $value1, $value2 );
```

as it is a static method it can also be called like this 

```
Sonar\Validate::Min( $value1, $value2 );
```

**$value1** is the data to check the length of.<br /><br />
**$value2** is the minimum length.<br /><br />

<h2>Maximum</h2>

This method checks the Maximum length.

### Usage

```
$validation->Max( $value1, $value2 );
```

as it is a static method it can also be called like this 

```
Sonar\Validate::Max( $value1, $value2 );
```

**$value1** is the data to check the length of.<br /><br />
**$value2** is the maximum length.<br /><br />

<h2>Matches</h2>

This method checks if 2 values match each other using _===_.

### Usage

```
$validation->Matches( $value1, $value2 );
```

as it is a static method it can also be called like this 

```
Sonar\Validate::Matches( $value1, $value2 );
```

**$value1** is the first value to compare.<br /><br />
**$value2** is the second value to compare.<br /><br />

<h2>Unique</h2>

This method checks if the data is unique.

### Usage

```
$validation->Unique( $id, $value, $tablename );
```

**$id** is the field/column to check.<br /><br />
**$value** is the value to check.<br /><br />
**$tablename** is the table name to check if the value is unique.<br /><br />

<h2>Exists</h2>

This method checks if the data already exists in the database.

### Usage

```
$validation->Exists( $id, $value, $tablename );
```

**$id** is the field/column to check.<br /><br />
**$value** is the value to check.<br /><br />
**$tablename** is the table name to check if the value already exists.<br /><br />

<h2>Email</h2>

This method checks if the value is of type email.

### Usage

```
$validation->Email( $value );
```

as it is a static method it can also be called like this 

```
Sonar\Validate::Email( $value );
```

**$value** is the value to check.<br /><br />

<h2>URL</h2>

This method checks if the value is a URL.

### Usage

```
$validation->URL( $value );
```

as it is a static method it can also be called like this 

```
Sonar\Validate::URL( $value );
```

**$value** is the value to check.<br /><br />

<h2>Numeric</h2>

This method checks if the value is a number.

### Usage

```
$validation->Numeric( $value );
```

as it is a static method it can also be called like this 

```
Sonar\Validate::Numeric( $value );
```

**$value** is the value to check.<br /><br />
