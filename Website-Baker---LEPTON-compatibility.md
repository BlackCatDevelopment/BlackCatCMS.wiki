While Black Cat CMS is based on LEPTON 1.x, which is itself based on Website Baker 2.8, lots of changes where made in the code base. One important change is the renaming of constants, which start with 'CAT_' in most cases now.

To keep backward compatibility to WB and LEPTON, we created a file called `wb2compat.php` which is located in the framework folder. If you miss a constant that is used by a module created for WB or LEPTON, you may add it to that file like this:

    define('<WB/LEPTON Constant name>', <CAT_CONSTANT>);

Example:

    define('WBMAILER_DEFAULT_SENDERNAME', CATMAILER_DEFAULT_SENDERNAME );