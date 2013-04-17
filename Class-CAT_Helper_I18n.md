This is for internationalization, which means 'translating language strings from one language into another'.

### _Object_ getInstance( _String_ $lang = NULL )

Despite most getInstance() methods of other helper classes, this one takes an optional param. If omitted, the LANGUAGE constant is used. If you need a handler for another language, just create a new instance giving the language token. For example, if LANGUAGE is 'DE' and you wish a handle for 'NO', use

    $no_lang = CAT_Helper_I18n::getInstance('NO');

### _Void_ init( _String_ $var = NULL )

Used internally.

### _Void_ addFile( _String_ $file, _String_ $path = NULL, _String_ $var = NULL )

Used to add a language file at run-time. Core language files and files that are provided by the currently used modules (on a page) are added automatically.

The first param is the name of the language file, complete with suffix. The other params are optional. If the file is located outside the default language path (which is <CORE>/languages for the core and <CORE>/modules/<MODULE>/languages for modules), you can give the path to use as second param. `$var` is the name of the array var used to hold the language strings; it defaults to `$LANG` und should normally not be altered.

Example:

    $admin->lang->addFile(LANGUAGE.'.php',sanitize_path(CAT_PATH.'/modules/'.WYSIWYG_EDITOR.'/languages'));

This one is taken from the WYSIWYG-Admin tool. It is used to load the language file of the currently used WYSIWYG editor. As that file is outside the default paths (not located in <CORE>/languages and not in the current module path), the path is given as second param.

	checkFile( $file, $check_var, $check_only = false )
	checkLang($lang)
	setPath( $path, $var = NULL )
	getLang()
	translate( $msg, $attr = array() )
	dump( $prefix = NULL )
	parseFile( $file )
	getMatchCount()
	isLoaded( $file )
	getCharsets()
	getBrowserLangs( $strict_mode = true )