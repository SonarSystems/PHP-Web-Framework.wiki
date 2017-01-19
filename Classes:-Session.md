# Session Class

This class provides functionality to site sessions. The class methods are static so does not need an object for usage.

## Contents

1. <a href="#exists">Exists</a>
2. <a href="#put">Put</a>
3. <a href="#get">Get</a>
4. <a href="#delete">Delete</a>
5. <a href="#flash">Flash</a>

<h2>Exists</h2>

This method checks if a session exists.

### Usage:

```
Sonar\Session::Exists( $name );
```

**$name** is the name of the session to check.<br /><br />

<h2>Put</h2>

This method checks sets a session.

### Usage:

```
Sonar\Session::Put( $name, $value );
```

**$name** is the name of the session to set.<br /><br />
**$value** is the data to assign with the session.<br /><br />

<h2>Get</h2>

This method checks gets a session.

### Usage:

```
Sonar\Session::Get( $name );
```

**$name** is the name of the session to get.<br /><br />

<h2>Delete</h2>

This method checks deletes a session.

### Usage:

```
Sonar\Session::Delete( $name );
```

**$name** is the name of the session to delete.<br /><br />

<h2>Flash</h2>

This method sends a message that can be displayed/flashed on another view/page, great for contextual information between views/pages.

### Usage:

```
Sonar\Session::Flash( $name, $string = '' );
```

**$name** is the name of the session to flash.<br /><br />
**$string** is the message to send.<br /><br />

_If a message has already been flashed then it will be retrieved then deleted, other it will be set._