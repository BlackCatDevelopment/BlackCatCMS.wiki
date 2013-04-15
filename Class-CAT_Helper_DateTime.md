The Date and Time Helper class replaces `timezones.php` located in `framework` subfolder, and `date_formats.php`, `time_formats.php` and `timezones.php` in `backend/interface` subfolder. 

All methods are static, but can also be used in OO context.

# Methods

## Check / Validate

### _Boolean_ checkDateformat( _String_ $date_format )

Checks given `$date_format` against list defined in `getDateFormats()`. Returns `true` if it is a valid format, `false` otherwise.

### _Boolean_ checkTimeformat( _String_  $time_format )

Checks `$time_format` against list defined in `getTimeFormats()`. Returns `true` if it is a valid format, `false` otherwise.

### _Boolean_ checkTZ( _String_ $tz )

Checks `$tz` against list returned by `getTimezones()`. Returns `true` if it is valid, `false` otherwise.

## Get

### _String_ getDate( _Optional String_ $t=NULL, _Optional Boolean_ $long=false )

Returns a formatted date string. If `$t` is omitted, `time()` is used. If `$long` is set to true, long format is used (uses `getDefaultDateFormatLong()`), short otherwise (`getDefaultDateFormatShort()`).

### _String_ getTime( _Optional String_ $t=NULL )

Returns a formatted time string. If `$t` is omitted, `time()` is used. Uses `getDefaultTimeFormat()` to get the time format.

### _String_ getDateTime( _Optional String_ $t=NULL )

Returns formatted date AND time. If `$t` is omitted, `time()` is used. Combines `getDefaultDateFormatShort()` and `getDefaultTimeFormat()` to format the string.

### _Array_ getTimezones()

Interface to `DateTimeZone::listIdentifiers()`. Returns a full list of all available timezones.

### _Array_ getTimeFormats()

Replacement for `backend/interface/time_formats.php`. Returns a list of predefined time format strings. In addition, if the actual loaded language file defines a var `$language_time` and the format is not already in the list, it will be added.

### _Array_ getDateFormats()

Replacement for `backend/interface/date_formats.php`. Returns a list of predefined date format strings. In addition, if the actual loaded language file defines a var `$language_date_long` and the format is not already in the list, it will be added. There may be also a var `$language_date_short` that is used the same way.

### _String_ getDefaultTimeFormat()

Returns one of these values, in this order:

* TIME_FORMAT if set in session;
* DEFAULT_TIME_FORMAT settings from database;
* `$language_time` of currently loaded language file;
* '%H:%i'

The first value that is set will be returned.

### _String_ getDefaultDateFormatShort()

Returns one of these values, in this order:

* DATE_FORMAT_SHORT if set in session;
* DEFAULT_DATE_FORMAT_SHORT constant;
* `$language_date_short` of currently loaded language file;
* DEFAULT_DATE_FORMAT constant;
* '%d-%m-%Y'

The first value that is set will be returned.

### _String_ getDefaultDateFormatLong()

Returns one of these values, in this order:

* DEFAULT_DATE_FORMAT settings from database;
* `$language_date_long` of currently loaded language file;
* '%x' (Preferred date representation based on locale, without the time)

The first value that is set will be returned.
