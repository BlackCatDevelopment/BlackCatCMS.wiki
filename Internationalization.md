Internationalization means the automatic "translation" of language strings into different languages. This is done by having separate language files for each language, containing an array of strings.

In LEPTON2BCE, Internationalization is much more intuitive than in v1.x. Instead of using more or less meaningless array keys, we use the complete English language string as the key.

Example:

In your PHP file:
    $wb->lang->translate('This is a simple example about how to use complete language strings in your source code');

In your language file (here: DE.php):
    $LANG = array(
        'This is a simple example about how to use complete language strings in your source code'
            => 'Dies ist ein einfaches Beispiel, wie man komplette Sprachstrings im Sourcecode verwendet',
    );

