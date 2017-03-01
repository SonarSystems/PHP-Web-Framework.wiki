# Removing External Libraries

Any libraries not required can be removed using 2 easy steps:
* Disable library usage in framework
* Remove library from framework directory

## Contents

1. <a href="#removegooglerecaptcha">Remove Google ReCAPTCHA</a>
2. <a href="#removehybridauth">Remove hybridauth</a>
3. <a href="#removephpmailer">Remove PHPMailer</a>

<h2 id="removegooglerecaptcha">Remove Google ReCAPTCHA</h2>

This shows you the process of removing the Google ReCAPTCHA library.<br />

### Step 1: Disable library in framework

Open core/__CONFIGS/SECURITY_CONFIG.php<br />

Change the enabled property to false:

```
$array = array(
    'GooglereCAPTCHA' => array(
        'enabled' => true,
        'sitekey' => '',
        'secretkey' => '',
    )
);
```

The new config should look something like this:

```
$array = array(
    'GooglereCAPTCHA' => array(
        'enabled' => false,
        'sitekey' => '',
        'secretkey' => '',
    )
);
```