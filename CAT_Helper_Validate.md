The validate class allows to validate form data on a very basic level. It replaces the old get_get(), get_post() and get_session() methods Website Baker and LEPTON 1.x provided to get data from $_GET, $_POST and $_SESSION, as they did not do any validation.

## getInstance()

Get an instance. Example: `$val = CAT_Helper_Validate::getInstance();`

## get( $global, $key, $require = NULL )

Generic method used by `sanitizePost()`, `sanitizeGet()` and `fromSession()`. It may be used directly to retrieve/sanitize data from any superglobal like `$_POST`, `$_SERVER` etc.

Example:

    $value = $val->get( '_SERVER', 'REMOTE_ADDR' ); # no validation!
    $value = $val->get( '_POST', 'myfieldname', 'numeric' ); # validate using is_numeric()

You can use any name as $require an `is_*()` method exists for. Examples: 'scalar' (`is_scalar()`), 'array' (`is_array()`), 'int' (`is_int()`), and so on.

## add_slashes($input)

Moved from `class.wb.php`. `magic_quotes` aware method to add slashes to `$input`.

## strip_slashes($input)

Same as above, but removes slashes.

## sanitizePost( $field, $require=NULL, $escape = false )

Convenience method. Uses `get()` to retrieve and optional sanitize `$_POST` data. If `$escape` is set to `true`, `add_slashes()` is used to ... well, add slashes. ;)

## sanitizeGet($field,$require=NULL)

Convenience method. Uses `get()` to retrieve and optional sanitize `$_GET` data.

## fromSession($field,$require=NULL)

Convenience method. Uses `get()` to retrieve and optional sanitize `$_SESSION` data.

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
