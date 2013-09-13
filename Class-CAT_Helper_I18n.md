This is for internationalization, which means 'translating language strings from one language into another'.

This is an API reference. To get some more usage instructions, see https://github.com/webbird/LEPTON_2_BlackCat/wiki/Internationalization.

### _Object_ getInstance( _String_ $lang = NULL )

Despite most getInstance() methods of other helper classes, this one takes an optional param. If omitted, the LANGUAGE constant is used. If you need a handler for another language, just create a new instance giving the language token. For example, if LANGUAGE is 'DE' and you wish a handle for 'NO', use

    $no_lang = CAT_Helper_I18n::getInstance('NO');

### _Void_ init( _String_ $var = NULL )

Used internally.

### _Void_ addFile( _String_ $file, _String_ $path = NULL, _String_ $var = NULL )

Used to add a language file at run-time. Core language files and files that are provided by the currently used modules (on a page) are added automatically.

The first param is the name of the language file, complete with suffix. The other params are optional. If the file is located outside the default language path (which is <CORE>/languages for the core and <CORE>/modules/<MODULE>/languages for modules), you can give the path to use as second param. `$var` is the name of the array var used to hold the language strings; it defaults to `$LANG` und should normally not be altered.

Example:

    $backend->lang()->addFile(LANGUAGE.'.php',sanitize_path(CAT_PATH.'/modules/'.WYSIWYG_EDITOR.'/languages'));

This one is taken from the WYSIWYG-Admin tool. It is used to load the language file of the currently used WYSIWYG editor. As that file is outside the default paths (not located in <CORE>/languages and not in the current module path), the path is given as second param.

### _Boolean_ checkFile( _String_ $file, _String_ $check_var, _String_ $check_only = false )

Used internally to check if a given language file is valid. 

### _Boolean_ checkLang( _String_ $lang )

Checks given language token. This must be a two-letter-string like 'DE' or 'EN'. Returns true if the token is valid, false otherwise.

### _Void_ setPath( _String_ $path, _String_ $var = NULL )

Used to set a global language path. (<CORE>/languages by default)

### _String_ getLang()

Returns the language token of the loaded language.

### _String_ translate( _String_ $msg, _Array_ $attr = array() )

This is the main method. `$msg` is the string to be translated, the optional `$attr` array can contain a list of placeholders to be replaced by current values.

### _Array_ dump( _String_ $prefix = NULL )

Allows to dump all loaded language strings. If you set `$prefix`, only strings beginning with that prefix are returned.

### _Array_ parseFile( _String_ $file )

Parse given file for `translate()` calls; returns an array of strings. Can be used to extract all language strings from a file.

### _String_ getMatchCount()

Returns the current value of private var _last_matches. This is set by `parseFile()`.

### _Boolean_ isLoaded( _String_ $file )

Checks if the given file is already loaded.

### _Array_ getCharsets()

Moved from ./backend/interface/charsets.php. Returns a list of supported charsets. This list is hardcoded at the moment.

### getBrowserLangs( _Boolean_ $strict_mode = true )

Tries to figure out the browser language.