# Token Class

This class provides functionality to handle session tokens. The class methods are static so does not need an object for usage.

## Contents

1. <a href="#generate">Generate</a>
2. <a href="#check">Check</a>

<h2>Generate</h2>

This method sets a token.

### Usage:

```
Sonar\Token::Generate( );
```

<h2>Check</h2>

This method checks if the token from the front end is correct to prevent XSS and XSF.

### Usage:

```
Sonar\Token::Check( $token );
```

**$token** is the token to check.<br /><br />
