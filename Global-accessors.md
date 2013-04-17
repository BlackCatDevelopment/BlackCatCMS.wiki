There are some functions that are needed nearly everywhere, like I18n (translate language strings) or debugging/logging. The base class CAT_Object has accessor functions for several needs. You can use the accessor methods with every helper. So if you have, for example, an instance of CAT_Helper_Validate, you can use $instance->method().

**Internationalization**

lang()

There is a `lang` var in `$wb` and `$admin`, but using this you will always have to know in which context you are at the moment. You can use the `lang()` accessor with every helper instead.

Example: 

    $wb->lang->translate() ---> CAT_Helper_Validate::getInstance()->lang()->translate()

**Database access**

db() 

As we plan to replace the database class in the next release (not 1.0), we introduced an accessor method to get the database handle. Use it as you would use the `$database` global.

Example: 

    $database->query() ---> CAT_Helper_Validate::getInstance()->db()->query()

**Logging**

log()
logInfo  ()
logNotice()
logWarn  ()
logError ()
logFatal ()
logAlert ()
logCrit  ()
logEmerg ()
logDebug ()