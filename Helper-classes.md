The new Helper classes, introduced with LEPTON v2.0, basically address following tasks:

## Specialization

Every Helper class addresses a very specialized task. For example, there is a Directory Helper providing methods for working with files and folders, or an Upload Helper for easier upload handling.

## API Abstraction

Some classes, like the ZIP Helper, are wrappers around other classes, like PclZip. This allows to use specialized external classes that may be replaced later without changing the API.

## Easier use for modules

Modules can include Helper classes directly or by using the new core method $wb->get_helper(). In combination with the API abstraction mentioned above, this makes it easy to use.

# Namespace

> LEPTON_Helper_*

# Folder

> [LEPTON install dir]/framework/LEPTON/Helper/*

# Available classes

* [LEPTON_Helper_Addons](https://github.com/webbird/LEPTON_2_BlackCat/wiki/Class-LEPTON_Helper_Addons)
* [LEPTON_Helper_Array](https://github.com/webbird/LEPTON_2_BlackCat/wiki/Class-LEPTON_Helper_Array)
* [LEPTON_Helper_Directory](https://github.com/webbird/LEPTON_2_BlackCat/wiki/Class-LEPTON_Helper_Directory)
* LEPTON_Helper_DropLEP
* LEPTON_Helper_I18n
* LEPTON_Helper_Image
* LEPTON_Helper_KLogger
* LEPTON_Helper_ListBuilder
* LEPTON_Helper_Upload
* LEPTON_Helper_Zip

