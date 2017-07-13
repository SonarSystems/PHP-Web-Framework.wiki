# elements Folder

## Contents

1. <a href="#headerphp">FOOTER.php</a>
2. <a href="#footerphp">HEADER.php</a>
3. <a href="#sub-folder">SUB Folder</a>

<h2>FOOTER.php</h2>

This file is used as the footer code for every page/view. Add any code in addition to the existing framework code for your footer inside it.

<h2>HEADER.php</h2>

This file is used as the header code for every page/view. Add any code in addition to the existing framework code for your header inside it.

<h2>SUB Folder</h2>

This folder contains the following:

### FAVICON.php

This file provides an easy way of implementing a cross platform favicon, the files of which reside inside of public/img/favicons/

To generate a set of cross platform favicons use the following link <a href="http://realfavicongenerator.net/">http://realfavicongenerator.net/</a>

### METATAGS.php

This file contains all meta tags and any future additions/revisions to the meta tags.

### JavaScript Folder

#### END_OF_BODY.js

This file is used to include any JavaScript code at the end of your body before the closing </body> tag. This is sometimes a requirement/recommendation for external libraries, this file provides an easy way of adding it without  overloading the amount of content inside the FOOTER.php element file.

#### START_OF_BODY.js

This file is used to include any JavaScript code at the start of your body after the opening <body> tag. This is sometimes a requirement/recommendation for external libraries, this file provides an easy way of adding it without  overloading the amount of content inside the HEADER.php element file.