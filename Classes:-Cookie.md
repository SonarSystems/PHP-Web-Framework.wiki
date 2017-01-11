# Config Class

This class provides commenting functionality for browser cookies. The class methods are static so does not need an object for usage.

## Contents

1. <a href="#exists">Exists</a>
2. <a href="#get">Get</a>
3. <a href="#put">Put</a>
4. <a href="#delete">Delete</a>

<h2>Exists</h2>

This method checks if a cookie already exists.

### Example Usage:

```
Sonar\Cookie::Exists( $name );
```

**$name** is the name of the cookie to check.

<h2>Get</h2>

This method retrieves a particular cookie.

### Example Usage:

```
Sonar\Cookie::Get( $name );
```

**$name** is the name of the cookie to retrieve.

<h2>Put</h2>

This method sets a cookie.

### Example Usage:

```
Sonar\Cookie::Put( $name, $value, $expiry );
```

**$name** is the name of the cookie to set.<br /><br />
**$value** is the data to assign to the cookie.<br /><br />
**$expiry** is how long the cookie will survive before going moldy.

<h2>Delete</h2>

This method deletes cookie.

### Example Usage:

```
Sonar\Cookie::Delete( $name );
```

**$name** is the name of the cookie to delete.