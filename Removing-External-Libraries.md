# Removing External Libraries

Any libraries not required can be removed using 2 easy steps:
* Disable library usage in framework
* Remove library from framework directory

## Contents

1. <a href="#remove-google-recaptcha">Remove Google ReCAPTCHA</a>
2. <a href="#remove-hybridauth">Remove hybridauth</a>
3. <a href="#remove-phpmailer">Remove PHPMailer</a>

<h2>Remove Google ReCAPTCHA</h2>

This shows you the process of removing the Google ReCAPTCHA library.<br />

### Step 1: Disable library in framework

Open **core/__CONFIGS/SECURITY_CONFIG.php**<br />

Change the **enabled** property to **false**:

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

### Step 2: Remove library from framework directory

Go to **libs/** folder and remove the folder titled **GoogleReCAPTCHA**

<h2>Remove hybridauth</h2>

This shows you the process of removing the hybridauth library.<br />

### Step 1: Disable library in framework

Open **core/__CONFIGS/SOCIAL_CONFIG.php**<br />

Change the **isEnabled** property to **false**:

```
$array = array(
    'isEnabled' => array(
        'hybridAuth' => true,
        'google' => true,
        'facebook' => true
    )
);
```

The new config should look something like this:

```
$array = array(
    'isEnabled' => array(
        'hybridAuth' => false,
        'google' => true,
        'facebook' => true
    )
);
```

### Step 2: Remove library from framework directory

Go to **libs/** folder and remove the folder titled **hybridauth**

<h2>Remove PHPMailer</h2>

This shows you the process of removing the PHPMailer library.<br />

### Step 1: Disable library in framework

Open **core/__CONFIGS/EMAIL_CONFIG.php**<br />

Change the **isEnabled** property to **false**:

```
$array = array(
    'isEnabled' => true
);
```

The new config should look something like this:

```
$array = array(
    'isEnabled' => false
);
```

### Step 2: Remove library from framework directory

Go to **libs/** folder and remove the folder titled **PHPMailer**