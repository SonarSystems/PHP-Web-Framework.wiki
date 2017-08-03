# Email Class

This class provides email functionality from the external PHPMailer library.

This class extends the **__Error** class which provides an easy to use error system.

## Contents

1. <a href="#constructor">Constructor</a>
2. <a href="#send">Send</a>

<h2>Constructor</h2>

This simply constructs the class.

### Example Usage:

```
$email = new Sonar\Email( );
```

<h2>Send</h2>

This method sends an email.

### Usage

```
$email->Send( $to = array( ), $from = array( ), $replyTo = array( ), $subject, $body, $isTemplate = false, $variables = false );
```

**$to** is all the recipients email addresses.<br /><br />
**$from** is the email address of the sender.<br /><br />
**$replyTo** is the email address that the recipient would send a response to.<br /><br />
**$subject** is the subject line of the email to send.<br /><br />
**$body** is the body of the email to send, it can also be a template name instead, if it is then send $isTemplate to true.<br /><br />
**$isTemplate** whether or not you are using a template file from the templates. This parameter is optional<br /><br />
**$variables** are any variables to pass to the template file. This parameter is optional.<br /><br />

### Example

```
$email->send(
    array(
        array( $emailAddress, $username )
    ),
    array( "support@sonarsystems.co.uk", "Sonar Systems" ), // from
    array( "support@sonarsystems.co.uk", "Sonar Systems" ), // reply to
    "Activation Email", // subjects
    "_ActivationTemplate.php", // body/template
    true,
    array( // should only be a 1D array
        "&&activationURL&&" => Sonar\Config::get( "website/domainName" ).Sonar\Config::get( "website/root" )."/home/activate/".$salt."/".$username
    )
);
```