CAT_Object is the base class for all other classes located in `./framework/CAT` subfolder.

# Class methods

## config( $option, $value = NULL )
## printError
## printFatalError
## sanitizePath
## debug

# Class vars

* $lang  
    accessor to CAT_Helper_I18n instance (usage: $this->lang->translate(...))
* $_config  
    container for object configuration (access: $this->config('<Var>'[, <NewVal>]))