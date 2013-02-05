With the new improved WYSIWYG_Admin Admin-Tool, each editor may ship it's own config class to provide any number of configurable options. By default, the following options are provided:

* Editor skin
* Toolbar
* Width
* Height

## The c_editor class

If a WYSIWYG editor ships a class file `c_editor.php`, that class is loaded when WYSIWYG_Admin presents the settings. The `c_editor` class must inherit from the `c_editor_base` class included with WYSWIWYG_Admin.

    require sanitize_path(realpath(dirname(__FILE__).'/../wysiwyg_admin/c_editor_base.php'));
    final class c_editor extends c_editor_base {...}

### Class vars

**private** _$default_skin_

Contains the name of the default skin. Used by `getSkin()` to return a default value if no skin is set. This is NULL by default, so it should be overridden.

**private** _$default_height_ 

Default editor height if no other value is set by the user. Used by `getHeight()`. Default value is '250px';

**private** _$default_width_ 

Default editor width if no other value is set by the user. Used by `getWidth()`. Default value is '100%';

### Class methods

The following class methods **must** be defined by the `c_editor` class:

_Scalar_ **getSkinPath()**

Must return the path where skins are located. Example:

    public function getSkinPath()
    {
        return sanitize_path(realpath(dirname(__FILE__).'/ckeditor/skins'));
    }

  
_Scalar_ **getPluginsPath()**

Must return the path where additional plugins are located.


_Array_ **getToolbars()**

Must return a list of available toolbar configurations.


The following class methods **can** be defined by the `c_editor` class:

    getHeight(&$config)
    getWidth(&$config)
    getSkin(&$config)
    getSkins($skin_path)

There are default functions defined in the base class that should fit in most cases.

## Additional options

There may be additional options that should be presented by WYSIWYG_Admin. In most cases, it is not useful to show each and every option an editor provides, but there may be some that are important.

The `c_editor` class may override the `getAdditionalSettings()` method of the base class in this case. It must return an array with some info about the settings. Example:

    public function getAdditionalSettings()
    {
        return array(
            array( 'name' => 'autoParagraph', 'type' => 'boolean', 'default' => 'false' )
        );
    }

* name  
    The name of the option
* type  
    Option type. 'boolean' creates a radio select with 'true' and 'false' as valid values.
* default  
    Default value
* requires  
    _Optional_ Name of a plugin that is required for this option

**Valid types**

* boolean
* number
* text
* selection

If type is 'selection', there must be a key 'options' containing an array of allowed values.

## Additional Plugins

A user may install additional plugins, or the author of the editor module may define some of the plugins included with the bundle as optional. 

The `c_editor` class may override the `getAdditionalPlugins()` method of the base class in this case. It must return an array with a list of additional plugins.