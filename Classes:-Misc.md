# Misc Class

This class provides functionality that doesn't have it's own class ATM. The class methods are static so does not need an object for usage.

## Contents

1. <a href="#changewebsitetitle">ChangeWebsiteTitle</a>
2. <a href="#generateloremipsumshorttext">GenerateLoremIpsumShortText</a>
3. <a href="#generateloremipsumlongtext">GenerateLoremIpsumLongText</a>
3. <a href="#copyright">Copyright</a>

<h2>ChangeWebsiteTitle</h2>

This method makes changes the sites title that appears in the browser tab.

### Usage:

```
Sonar\Misc::ChangeWebsiteTitle( $title );
```

**$title** is the new website title.<br /><br />

<h2>GenerateLoremIpsumShortText</h2>

This returns a single paragraph of Lorem Ipsum for design use.

<h2>GenerateLoremIpsumLongText</h2>

This returns a long piece of text of Lorem Ipsum for design use.

<h2>Copyright</h2>

This method returns copyright text with the current year.

### Usage:

```
Sonar\Misc::Copyright( $year );
```

**$year** is an optional parameter to override the current year.<br /><br />