The new Mail Helper Class creates an abstraction layer between the real mailer class used and the core / modules that need to use mailing functions.

# Methods

## Public

### _Object_ getInstance( _String_ $driver )

As this class works with different mailer classes, the name of the class (driver) you wish to use must be given as param to the `getInstance()` method. At the moment, there are two drivers available:

* PHPMailer
* Swift

Please note that the mailer class must be installed as an addon.

### _Boolean_ sendMail( _String_ $fromaddress, _String_ $toaddress, _String_ $subject, _String_ $message, _String_ $fromname )

This is a driver method. Sends a mail with subject `$subject` to `$toaddress` with mail body `$message`. 

`$wb->mail()` encapsulates this, using PHPMailer driver.

### _String_ getError()

Allows to retrieve the last error stored by `setError()`.

## Used internally

### init()

### setError($msg)