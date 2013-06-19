Every module and template installation file has to include a file info.php, which contains important information about the module name and version, the module author, license terms, etc.

# List of variables

## Modules

    $module_directory = '<Directory>';
    $module_name = '<Modulename>';
    $module_function = '<Function, see below>';
    $module_version = '<Version>';
    $module_platform = '<CMS Version required>';
    $module_author = '<Author name>';
    $module_license = '<License name>';
    $module_description = '<Short description of what the module does>';
    $module_guid = '<GUID>';

## Templates

    $template_directory = '<Directory>';
    $template_name = '<Template name>';
    $template_version = '<Version>';
    $template_platform = '<CMS Version required>';
    $template_author = '<Author name>';
    $template_license = '<License name>';
    $template_description = '<Short description>';
    $template_function = '<template|theme>';
    $template_license_terms = '<Additional usage terms>';
    $template_guid = '<GUID>';
    $template_variants = array();

## Language files

    $language_license
    $language_code
    $language_name
    $language_version
    $language_platform
    $language_author
    $language_guid

# Module types (var $module_function)

* page  
    Modules that add frontend functionality, like Shop, Gallery, News, ...
* library  
    Library modules, like Dwoo template engine, jQuery, ...
* tool  
    Admin Tool, modules that add backend only functionality, like Addons File Editor, Backup, ...
* snippet  
    Code snippets, need to have an include.php file that is required automatically
* wysiwyg  
    WYSIWYG Editors, like CKEditor, TinyMCE, ...
* widget  
    Widgets for use in the Backend (this is work in progress...)

# Template types (var $template_function)

* template  
    Frontend template
* theme  
    Backend theme

# Template variants (var $template_variants)

If a template has different variants (i.e. color combinations or similar), the list of variants can be listed in the $template_variants array. The variants are listed in the Backend under [Settings] -> [Backend].