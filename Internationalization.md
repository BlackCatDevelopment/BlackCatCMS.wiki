Internationalization means the automatic "translation" of language strings into different languages. This is done by having separate language files for each language, containing an array of strings.

In Black Cat CMS, Internationalization is much more intuitive than in LEPTON v1.x or Website Baker. Instead of using more or less meaningless array keys, we use the complete English language string as the key.

Example:

In your PHP file:

    $wb->lang->translate('This is a simple example about how to use complete language strings in your source code');

In your language file (here: DE.php):

    $LANG = array(
        'This is a simple example about how to use complete language strings in your source code'
            => 'Dies ist ein einfaches Beispiel, wie man komplette Sprachstrings im Sourcecode verwendet',
    );

## Using the new Lang Helper in JavaScripts

We also provide a small jQuery Plugin that allows to use the language strings defined in your language files in your JavaScripts, too. The JS is located in `./modules/lib_jquery/plugins/cattranslate`. To use it, just add it to your header.inc.php.

**Example:** 

    $mod_headers = array(
        'backend' => array(
            'js' => array(
                '/modules/lib_jquery/plugins/cattranslate/cattranslate.js',
            ),
        ),
    );

Now, you can use the `cattranslate()` JavaScript method to get any string located in the global language files, just as the strings located in the current module.

**Syntax:**

    cattranslate( string, elem, attributes, module );

* string  
    The original string
* elem _(optional)_  
    You may give a DOM element here; the JS will replace it's text with the translated string then
* attributes _(optional)_  
    Optional array of replacements
* module _(optional)_  
    Optional module name; the PHP will autoload the language file of the module if it exists