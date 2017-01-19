# Input Class

This class provides functionality to check and get input from GET & POST. The class methods are static so does not need an object for usage.

## Contents

1. <a href="#exists">Exists</a>
2. <a href="#get">Get</a>

<h2>Exists</h2>

This method makes checks if input exists for GET or POST.

### Usage:

```
Sonar\Input::Exists( $type );
```

**$type** is the type of data to check for, accepts either **$_POST** or **$_GET** as the type.<br /><br />

<h2>Get</h2>

This method makes gets input from a particular type.

### Usage:

```
Sonar\Input::Get( $item, $type );
```

**$item** is the item to get data for.<br /><br />
**$type** is the submission type for the data.<br /><br />

### Example:

```
Sonar\Input::Get( "Item1", $_POST );
```