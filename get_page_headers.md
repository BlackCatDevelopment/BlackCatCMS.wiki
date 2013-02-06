`get_page_headers()` completely replaces the old method `register_frontend_modfiles()`. It is defined in `./framework/functions.php`.

Include this call in the `<head>`-part of the template:

    <html>
        <head>
        <?php get_page_headers(); ?>
        ...more...
        </head>
        <body>
        ...
        </body>
    </html>

For Backend templates, use:

    {get_page_headers( "backend", true, "$section_name")}

There's no need to add different calls ('css','jquery',...) as with the old `register_frontend_modfiles()`.

The function is downward compatible and automatically loads the following files of all modules used on a page (if exist):

## CSS files

    <Module>/frontend.css (media: all)
    <Module>/css/frontend.css (media: all)
    <Module>/frontend_print.css (media: print)
    <Module>/css/frontend_print.css (media: print)
    <Template>/<PAGE_ID>.css (media: all)
    <Template>/css/<PAGE_ID>.css (media: all)
    <pages_directory>/<PAGE_ID>.css (media: all)
    <pages_directory>/css/<PAGE_ID>.css (media: all)

## JavaScript files

    <Module>/frontend.js
    <Module>/js/frontend.js
    <Template>/frontend.js
    <Template>/js/frontend.js
    <pages_directory>/frontend.js
    <pages_directory>/js/frontend.js
    droplets/js/mdcr.js

In addition, every module may deliver a configuration file `headers.inc.php` to define additional header info.

Note: The variable _$current_section_ is set automatically and contains the ID of the current section.

## File headers.inc.php

If you need to load more files than the default to the page header, you may define them in a file called `headers.inc.php`, which is placed in the module or template subdir. (I.e., where the `info.php` is located.) This way, it is also possible to do some checks in advance to load files only if needed to spare bandwidth.

**Example:** The module _MPForm_ includes a popup calender which uses a quite large CSS file. Using an appropriate `headers.inc.php`, it is now possible to check if the calendar is used on the current page, and to only load the CSS if really needed.

The definitions are made as a multidimensional array with name `$mod_headers`. 

**Example:** (taken from Freshcat backend theme)

    $mod_headers = array(
    	'backend' => array(
    		'meta' => array(
    			array(
    			)
    		),
    		'css' => array(
    			array(
    				'media'		=> 'screen',
    				'file'		=> 'css/basic.css'
    			)
    		),
    		'jquery' => array(
    			array(
    				'core'			=> true,
    				'ui'			=> true,
    				'ui-components'	=> array ( 'widget' , 'mouse', 'position' , 'resizable' , 'sortable' , 'menu' , 'autocomplete' , 'button' , 'dialog' , 'tabs' ),
    				'ui-effects'	=> array ( 'fade' ),
    				'all'			=> array ( 'jquery.highlight', 'jquery.cookies', 'tag-it', 'jquery.form' , 'jquery.livesearch' , 'jquery.smarttruncation' )
    			)
    		),
    		'js' => array(
    			array(
    				'all'			=> array( 'jquery.fc_set_tab_list.js' , 'jquery.fc_toggle_element.js' , 'jquery.fc_resize_elements.js', 'jquery.fc_show_popup.js' , 'general.js', 'pages_tree.js' ),
    				'individual'	=> array (
    					'pages'				=> 'backend_pages_modify.js',
    					'access'			=> 'backend_users_index.js',
    					'addons'			=> 'backend_addons.js',
    					'media'				=> 'backend_media.js',
    					'preferences'		=> 'backend_preferences.js',
    					'settings'			=> 'backend_settings_index.js',
    					'login_index'		=> 'login.js'
    				)
    			)
    		)
    	)
    );

### First level keys

There are only two valid values expected as the first level keys: **backend** and **frontend**. As you'd expect, definitions made for 'backend' are used in the backend and vice versa.

### Second level keys

* css  
    _multidimensional Array_  
    List of (additional) CSS files; there's no need to add frontend.css/backend.css here!
* js  
    _Array_  
    List of (additional) JavaScript files
* jquery  
    _multidimensional Array_  
    Allows to load the jQuery Core, the jQuery UI Core, an UI Theme, and UI effects. Please note that the correct order of the components is important. (Example: "dialog" requires "widget" and "mouse" to be loaded first.) The module author is responsible for a complete and correctly ordered list.
* meta  
    _Array_  
    List of META tags; used "as is", so set the complete HTML here!

### Valid keys for 'css' subkey

* media  
    _String_  
    HTML attribute "media"; see http://de.selfhtml.org/css/formate/einbinden.htm#link_media
* file  
    _String_  
    File name without path. If you place your CSS files in a subdirectory ('css', for example), set this to the relative path: 'file' => 'css/print.css'

### Valid keys for 'jquery' subkey

* core  
    _Boolean_  
    Load the jQuery Core yes/no. Set to "true" automatically if UI components are listed.
* ui  
    _Boolean_  
    Load the jQuery UI core yes/no. Set to "true" automatically if UI components are listed.
* theme  
    _String_  
    Name of an UI theme (directory name). The directory must exist in _lib_jquery/ui/themes_ and contain a file _jquery-ui.css_. By default, only a theme named "base" exists.
* ui-effects  
    _Array_  
    List of UI components to load. Please regard the correct order!

### Valid keys for 'js' subkey

These are only used in the backend! (This is for BE Themes only)

* all  
    _Array_  
    List of Javascripts to be loaded everywhere
* individual  
    _Array_  
    List of Javascripts to be loaded on special backend sections only. See example file above.