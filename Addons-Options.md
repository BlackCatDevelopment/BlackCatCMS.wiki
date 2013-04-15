    CREATE TABLE 'cat_addons' (
    	'addon_id' INT(11) NOT NULL AUTO_INCREMENT,
    	'type' VARCHAR(128) NOT NULL DEFAULT '',
    	'directory' VARCHAR(128) NOT NULL DEFAULT '',
    	'name' VARCHAR(255) NOT NULL DEFAULT '',
    	'description' TEXT NOT NULL,
    	'function' VARCHAR(255) NOT NULL DEFAULT '',
    	'version' VARCHAR(255) NOT NULL DEFAULT '',
    	'guid' VARCHAR(50) NOT NULL,
    	'platform' VARCHAR(255) NOT NULL DEFAULT '',
    	'author' VARCHAR(255) NOT NULL DEFAULT '',
    	'license' VARCHAR(255) NOT NULL DEFAULT '',
    	'installed' VARCHAR(255) NOT NULL DEFAULT '',
    	'upgraded' VARCHAR(255) NOT NULL DEFAULT '',
    	'removable' ENUM('Y','N') NOT NULL DEFAULT 'Y',
    	PRIMARY KEY ('addon_id'),
    	UNIQUE INDEX 'type' ('type', 'directory')
    )
    COLLATE='utf8_general_ci'
    ENGINE=InnoDB;

# New fields in comparison to Website Baker and LEPTON CMS

## installed

Contains the install timestamp.

## upgraded

This is the timestamp of the last update.

## removable

Some modules cannot be uninstalled without damaging the whole CMS. Examples: Dwoo template engine (lib_dwoo), WYSIWYG page type (wysiwyg), etc. So this column may contain 'Y' (default) or 'N' for non-removables.