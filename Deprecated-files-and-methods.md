We have moved a lot of methods to their own classes, but left the old ones for backward compatibility. Anyway, there are some methods that were removed completely.

Also, we have removed some files that cannot be used anymore.

# Version 1.0

## Removed settings

These are keys in the `settings` table we do not use anymore.

* **rename_files_on_upload**  
    In WB, this field contains a list of suffixes that are NOT ALLOWED to upload (Blacklist)  
    In LEPTON, it's a list of suffixes that are ALLOWED (Whitelist)  
    In both cases, the settings key name is misleading.  
    ---> we use `upload_allowed` instead, which can be a list of suffixes or mime types and contains a **whitelist**

## Removed files

* **./framework/addon.precheck.inc.php**  
    ---> use `CAT_Helper_Addons` instead
* **./framework/sys.constants.php**  
    AUTH_* moved to class CAT_Users; URL_HELP moved to initialize.php; removed others as they are not used
* **./backend/interface/charsets.php**  
    ---> use `CAT_Helper_I18n::getInstance()->getCharsets();` to get a list of known charsets
* **./backend/interface/er_levels.php**  
    ---> Error levels are defined in initialize.php; use `CAT_Registry::get('ER_LEVELS','array')` to retrieve the list 

## Removed methods

* **register_frontend_modfiles()**  
    Use [get_page_headers()](https://github.com/webbird/LEPTON_2_BlackCat/wiki/get_page_headers) without any params to replace all calls with only one
* **register_frontend_modfiles_body()**  
    Use [get_page_footers()](https://github.com/webbird/LEPTON_2_BlackCat/wiki/get_page_footers) without any params to replace all calls with only one
* **file_list()**  
    Only used by captcha, so moved there
* **get_home_folders()**  
    Never used (it was used only by admins/media/index.php, but this was completely rewritten)
* **remove_path()**  
    Never used
* **media_dirs_ro()**  
    Not used anymore (rewritten media management)
* **media_dirs_rw()**  
    Not used anymore (was used by admins/media/index.php)
* **get_subs()**  
    Moved to CAT_Helper_Page, but private there; used only internally

# Version 1.1 (not available yet)

## Removed methods

The methods are still available for backward compatibility, but should be replaced. Some do no longer do anything.

* **edit_module_css()**  
  Use `CAT_Helper_Addons::getEditModuleCSSForm($mod_dir,true)` instead
* **toggle_css_file()**
* **get_module_language_file()**
* **include_module_css()**
* **requires_module_js()**
* **requires_module_body_js()**
