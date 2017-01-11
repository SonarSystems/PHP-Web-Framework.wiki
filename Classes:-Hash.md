# Hash Class

This class provides hashing functionality. The class methods are static so does not need an object for usage.

## Contents

1. <a href="#make">Make</a>
2. <a href="#salt">Salt</a>
3. <a href="#unique">Unique</a>

<h2>Make</h2>

This method makes a <a href="https://www.youtube.com/watch?v=b4b8ktEV4Bg">sha256</a> hash and returns it.

### Example Usage:

```
Sonar\Hash::Make( $string, $salt = "" );
```

**$string** is the data to hash.<br /><br />
**$salt** is the optional <a href="https://www.youtube.com/watch?v=sjEeqtZ7Tw4">salt</a> to enhance the security of the hash.

<h2>Salt</h2>

This method makes a <a href="https://www.youtube.com/watch?v=sjEeqtZ7Tw4">salt</a> and returns it.

### Example Usage:

```
Sonar\Hash::Salt( $length );
```

**$length** is the length of the salt. A bigger number makes it more secure but also requires more processing power.

<h2>Unique</h2>

This method makes a unique hashed ID and returns it.

### Example Usage:

```
Sonar\Hash::Unique( );
```