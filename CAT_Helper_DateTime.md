The Date and Time Helper class replaces `timezones.php` located in `framework` subfolder, and `date_formats.php`, `time_formats.php` and `timezones.php` in `backend/interface` subfolder. For backward compatibility, these files are still there, but use the helper.

# Methods

## getTimezones()

Interface to `DateTimeZone::listIdentifiers()`. Returns a full list of all available timezones.

## getTimeFormats()

Replacement for `backend/interface/time_formats.php`. Returns a list of predefined time format strings. In addition, if the actual loaded language file defines a var `$language_time` and the format is not already in the list, it will be added.

