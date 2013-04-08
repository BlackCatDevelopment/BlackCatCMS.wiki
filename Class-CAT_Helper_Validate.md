The validate class allows to validate form data on a very basic level. It replaces the old get_get(), get_post() and get_session() methods Website Baker and LEPTON 1.x provided to get data from $_GET, $_POST and $_SESSION, as they did not do any validation.

## getInstance()

Get an instance. Example: `$val = CAT_Helper_Validate::getInstance();`

## get( $global, $key, $require = NULL, $escape = false )

Generic method used by `sanitizePost()`, `sanitizeGet()` and `fromSession()`. It may be used directly to retrieve/sanitize data from any superglobal like `$_POST`, `$_SERVER` etc.

Example:

    $value = $val->get( '_SERVER', 'REMOTE_ADDR' ); # no validation!
    $value = $val->get( '_POST', 'myfieldname', 'numeric' ); # validate using is_numeric()

`$require` addresses any available `is_*()` method. Examples: 'scalar' (`is_scalar()`), 'array' (`is_array()`), 'int' (`is_int()`), and so on. See http://www.php.net/manual/de/ref.var.php for a list of methods you may use.

If `$escape` is set to `true`, `add_slashes()` is used to ... well, add slashes. ;)

All shortcut methods (see below) have the same params excluding the first one, which is the name of the superglobal.

## sanitizePost( $field, $require=NULL, $escape = false )

Convenience method. Uses `get()` to retrieve and optional sanitize `$_POST` data. 

## sanitizeGet( $field, $require=NULL, $escape = false )

Convenience method. Uses `get()` to retrieve and optional sanitize `$_GET` data.

## sanitizeServer( $field, $require=NULL, $escape = false )

Convenience method. Uses `get()` to retrieve and optional sanitize `$_SERVER` data.

## fromSession( $field, $require=NULL, $escape = false )

Convenience method. Uses `get()` to retrieve and optional sanitize `$_SESSION` data.
Note: There's also a `sanitizeSession()` method to meet the naming conventions.

# Convenience methods using filter_var()

## sanitize_string($string)

Uses `FILTER_SANITIZE_STRING` to sanitize `$string`.

## sanitize_email($address)

Uses `FILTER_SANITIZE_EMAIL` to sanitize `$string`.

## sanitize_url($address)

Uses `FILTER_SANITIZE_URL` to sanitize `$string`. **In addition**, it removes/replaces all occurences of something like `/../`, `//`, `bla/./bloo` and so on to convert relative URLs to real ones.

## validate_string($string)

Uses `FILTER_VALIDATE_STRING` to validate `$string`.

## validate_ip($ip)

Uses `FILTER_VALIDATE_IP` to validate `$string`.

## validate_email($address)

Uses `FILTER_VALIDATE_EMAIL` to validate `$string`.

## validate_url($address)

Uses `FILTER_VALIDATE_URL` to validate `$string`.

# Helper functions

## add_slashes($input)

Moved from `class.wb.php`. `magic_quotes` aware method to add slashes to `$input`.

## strip_slashes($input)

Same as above, but removes slashes.