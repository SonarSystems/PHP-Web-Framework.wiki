# Config Class

This class provides commenting functionality to access the configuration files. The class method(s) are static so does not need an object for usage.

## Contents

1. <a href="#get">Get</a>

<h2>Get</h2>

This method retrieves data for a particular configuration.

### Example Usage:

```
Sonar\Config::Get( $path = null );
```

**$path** is the configuration you would like to get.<br /><br />

### Example Usage

```
Config::get( "mysql/enabled" );
```

This would retrieve the data for **enabled** which is part of the **mysql** configuration