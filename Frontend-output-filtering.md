We've created an replacement of the `output_filter` module which is shipped with WB and LEPTON v1.x, which is called **blackcatFilter**.

The filter code can be shipped as a PHP file, located in the `filter` subfolder of the module, or placed directly in the database table.

JavaScript can be shipped as a JS file, located in the `js` subfolder of the module.

Filters can be activated or deactivated globally only for now. We may offer an option to do this on a per-page-base later, but as this adds more complexity (and needs more know how on side of the admin), we will only do this if it is requested very emphatically. ;)

# Database structure

    CREATE TABLE `cat_mod_filter` (
    	`filter_name` VARCHAR(50) NOT NULL,
    	`module_name` VARCHAR(50) NULL DEFAULT NULL,
    	`filter_description` TEXT NULL,
    	`filter_code` TEXT NULL,
    	`filter_active` ENUM('Y','N') NOT NULL DEFAULT 'Y',
    	UNIQUE INDEX `filter_name_module_name` (`filter_name`, `module_name`)
    )
    COMMENT='Successor of Output Filters'
    COLLATE='utf8_general_ci'
    ENGINE=InnoDB;

# Methods

## executeFilters(&$content)

Used by the core, do not call from anywhere else!

## register_filter_js($file,$position='head')

Allows filters to add JavaScript files that will be added to `<head>` (default) or `<body>`.

## register_filter_onload($code)

Allows filters to add JavaScript functions to `<body onload=...>`

## register_filter($filter_name,$module_directory,$filter_description=NULL,$filter_code=NULL)

Add filter to the database. Please note that this can only be called in installation context and requires the admin to have 'module_install' permissions.

## unregister_filter($filter_name,$module_directory)

Remove filter from the database. Please note that this can only be called in (un-)installation context and requires the admin to have 'module_uninstall' permissions.