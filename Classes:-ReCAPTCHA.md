# ReCAPTCHA Class

This class provides a container to use the Google ReCAPTCHA library.

This class extends the **__Error** class which provides an easy to use error system.

## Contents

1. <a href="#constructor">Constructor</a>
2. <a href="#getsections">GetSections</a>

<h2>Constructor</h2>

This simply constructs the class.

### Example Usage:

```
$recaptcha = new Sonar\ReCAPTCHA( );
```

<h2>GetSections</h2>

This method retrieves checks if the ReCAPTCHA button has been successfully selected and passed.

### Usage

```
$recaptcha->Check( $forceLoad = true );
```