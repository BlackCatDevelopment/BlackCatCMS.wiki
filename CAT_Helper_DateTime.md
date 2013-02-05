The Date and Time Helper class replaces `timezones.php` located in `framework` subfolder, and `date_formats.php`, `time_formats.php` and `timezones.php` in `backend/interface` subfolder. For backward compatibility, these files are still there, but use the helper.

# Methods

## getTimezones()

Interface to `DateTimeZone::listIdentifiers()`. Returns a full list of all available timezones.

## getTimeFormats()

Replacement for `backend/interface/time_formats.php`. Returns a list of predefined time format strings. In addition, if the actual loaded language file defines a var `$language_time` and the format is not already in the list, it will be added.

## getDateFormats()

Replacement for `backend/interface/date_formats.php`. Returns a list of predefined date format strings. In addition, if the actual loaded language file defines a var `$language_date_long` and the format is not already in the list, it will be added. There may be also a var `$language_date_short` that is used the same way.

## getDefaultTimeFormat()

Returns one of these values, in this order:

* DEFAULT_TIME_FORMAT settings from database;
* `$language_time` of currently loaded language file;
* 'H:i'

The first value that is set will be returned.

## getDefaultDateFormatShort()

Returns `$language_date_short` of the currently loaded language file (if defined), or 'D-M-Y' as default.

## getDefaultDateFormatLong()

Returns one of these values, in this order:

* DEFAULT_DATE_FORMAT settings from database;
* `$language_date_long` of currently loaded language file;
* 'r'

The first value that is set will be returned.
