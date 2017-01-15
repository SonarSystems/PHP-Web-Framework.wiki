# Error Class

This class provides functionality to handle and maintain error. To only be used via inheritance from another class.

## Contents

1. <a href="#constructor">Constructor</a>
2. <a href="#adderror">AddError</a>
3. <a href="#errors">Errors</a>
4. <a href="#passed">Passed</a>

<h2>Constructor</h2>

As this class is designed to be only used from another class, it shouldn't be initialised manually.

<h2>AddError</h2>

This method adds an error to the error log.

### Usage

```
$email->AddError( $error );
```

**$error** is the error to add.

### Example

```
$email->AddError( "This is an example error." );
```

<h2>Errors</h2>

This method returns all of the errors that have been added into the log.

### Usage

```
$email->Errors( );
```

<h2>Passed</h2>

This method returns true if there no significant errors and false if there are. This needs to be set to true manually.

### Usage

```
$email->Passed( );
```