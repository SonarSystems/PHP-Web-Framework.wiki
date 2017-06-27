# Disable HEADER.php and FOOTER.php on Specific Pages

## Contents

1. <a href="#disable-header-and-footer">Disable Header and Footer</a>

<h2>Disable Header and Footer</h2>

To disable the HEADER.php and FOOTER.php file on any specific page. Just put a GET variable of **__NOHTML__=false** in the URL.

The following URL would be changed from:

```
http://www.example.com/
```

To this new URL:

```
http://www.example.com/?__NOHTML__=false
```