The new Helper classes, introduced with Black Cat CMS, basically address following tasks:

* **Specialization**  
  Every Helper class addresses a very specialized task. For example, there is a Directory Helper providing methods for working with files and folders, or an Upload Helper for easier upload handling.
* **API Abstraction**  
  Some classes, like the ZIP Helper, are wrappers around other classes, like PclZip. This allows to use specialized external classes that may be replaced later without changing the API.
* **Easier use for modules**  
  Modules can include Helper classes directly using `CAT_Helper_NAME::getInstance()`. (No `include` needed, this is handled by the CAT Autoloader.) In combination with the API abstraction mentioned above, this makes it easy to use.
* **Global accessors**  
    See https://github.com/webbird/LEPTON_2_BlackCat/wiki/Global-accessors

# Namespace

> CAT_Helper_*

# Folder

> [CAT install dir]/framework/CAT/Helper/*

# Usage

    CAT_Helper_NAME::getInstance()->METHOD()

You can always use `getInstance()` to get an object instance and store it in a var:

    $helper = CAT_Helper_NAME::getInstance();
    ... later ...
    $helper->METHOD();

# Available classes

* [CAT_Helper_Addons](https://github.com/webbird/LEPTON_2_BlackCat/wiki/Class-CAT_Helper_Addons)
* [CAT_Helper_Array](https://github.com/webbird/LEPTON_2_BlackCat/wiki/Class-CAT_Helper_Array)
* [CAT_Helper_Captcha](https://github.com/webbird/LEPTON_2_BlackCat/wiki/Class-CAT_Helper_Captcha)
* [CAT_Helper_DateTime](https://github.com/webbird/LEPTON_2_BlackCat/wiki/Class-CAT_Helper_DateTime)
* [CAT_Helper_Directory](https://github.com/webbird/LEPTON_2_BlackCat/wiki/Class-CAT_Helper_Directory)
* CAT_Helper_Droplet
* [CAT_Helper_I18n](https://github.com/webbird/LEPTON_2_BlackCat/wiki/Class-CAT_Helper_I18n)
* CAT_Helper_Image
* CAT_Helper_KLogger
* CAT_Helper_ListBuilder
* [CAT_Helper_Mail](https://github.com/webbird/LEPTON_2_BlackCat/wiki/Class-CAT_Helper_Mail)
* [CAT_Helper_Page](https://github.com/webbird/LEPTON_2_BlackCat/wiki/Class-CAT_Helper_Page)
* CAT_Helper_Protect
* CAT_Helper_Template
* CAT_Helper_Upload
* [CAT_Helper_Validate](https://github.com/webbird/LEPTON_2_BlackCat/wiki/CAT_Helper_Validate)
* CAT_Helper_Zip

