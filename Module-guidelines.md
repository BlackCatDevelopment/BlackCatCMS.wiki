THIS IS WORK IN PROGRESS! YOU ARE INVITED TO MAKE SUGGESTIONS FOR THESE GUIDELINES!

# File headers / Copyright headers

Any PHP file MUST have a copyright header. Other files - like CSS, templates, READMEs and so on - MAY have a copyright header.

See https://github.com/webbird/LEPTON_2_BlackCat/wiki/Copyright-headers for more information about copyright headers.

# Securing the CMS

## Include class.secure.php

Any PHP file MUST include the `class.secure.php`. This will protect the file from being called directly and restrict the number of files that are allowed to include the `config.php` directly. 

If you need a file to be allowed to include the `config.php` directly, you can use the `sec_register_file()` method of the Addons Helper class on installation. But please use this option carefully!

Code: 

    if (defined('CAT_PATH')) {
        if (defined('CAT_VERSION')) include(CAT_PATH.'/framework/class.secure.php');
    } elseif (file_exists($_SERVER['DOCUMENT_ROOT'].'/framework/class.secure.php')) {
        include($_SERVER['DOCUMENT_ROOT'].'/framework/class.secure.php');
    } else {
        $subs = explode('/', dirname($_SERVER['SCRIPT_NAME']));    $dir = $_SERVER['DOCUMENT_ROOT'];
        $inc = false;
        foreach ($subs as $sub) {
            if (empty($sub)) continue; $dir .= '/'.$sub;
            if (file_exists($dir.'/framework/class.secure.php')) {
                include($dir.'/framework/class.secure.php'); $inc = true;    break;
            }
        }
        if (!$inc) trigger_error(sprintf("[ <b>%s</b> ] Can't include class.secure.php!", $_SERVER['SCRIPT_NAME']), E_USER_ERROR);
    }

## Use Validate helper to sanitize form input

To improve security, modules MAY use the Validate helper class to sanitize/validate user input. If you decide to not use this class, you need to create your own form data validation. **Using unvalidated form data is NEVER allowed!**

See the [CAT_Helper_Validate](https://github.com/webbird/LEPTON_2_BlackCat/wiki/CAT_Helper_Validate) API reference for a list of available methods.