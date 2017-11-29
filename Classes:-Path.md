# Path Class

This class provides functionality to create the appropriate paths to resources on the server for this framework for proper use. The class methods are static so does not need an object for usage.

## Contents

1. <a href="#prependroot">PrependRoot</a>
2. <a href="#pathtoself">PathToSelf</a>
3. <a href="#to">To</a>

<h2>PrependRoot</h2>

This method adds the root path to a file that is unique to your website.

### Usage:

```
Sonar\Path::PrependRoot( $location = null );
```

**$location** is the location of the file within the public folder.<br /><br />

<h2>PathToSelf</h2>

This method returns the path of the current view.

### Usage:

```
Sonar\Path::PathToSelf( );
```

<h2>To</h2>

This method is identical to the method above, just named differently.