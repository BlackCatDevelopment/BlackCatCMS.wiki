The class CAT_Registry is a container for storing global values. It replaces direct define()'s for global constants, which are widely used in Website Baker and LEPTON. To keep backward compatibility, the definition of global constants is still possible.

All methods are static, but can be used in OO context, too.

## Methods

### _Object_ getInstance()

Used to get an instance, if you wish to use the class in OOP manner.

### _Boolean_ defined( _String_ $key )

Checks if a given key (var) is set. Just replace `defined('CONSTANT')` with `CAT_Registry::defined('CONSTANT')`.

### _Boolean_ exists( _String_ $key )

Same as `defined()`. (Well, in fact, `defined()` is a convenience method, while `exists()` does the work.)

### _Mixed_ get( _String_ $key, _String_ $require, _Mixed_ $default )

Retrieve the value of a global. With `$require`, an expected value type can be set, like 'array' if you need an array. This means also, if the global variable `$key` is set, but not of the required type, it will be treated als "not set"!

With `$default`, you may provide a default value to be returned if the global is not set or empty. This may be nicer than 
    
    $result = CAT_Registry::get('var') ? CAT_Registry::get('var') : 'default';

Example:

    $result = CAT_Registry::get('var', NULL, 'default');

### _Void_ register( _Mixed_ $key, _Mixed_ $value, _Boolean_ $as_const )

Register (set) a global. If `$key` as an array, the array keys will be used as globals and the values as their values. If `$as_const` is set to true, it uses `define()` to set costants. (For backward compatibility.)

### _Void_ set( _Mixed_ $key, _Mixed_ $value, _Boolean_ $as_const )

Same as `register()`, but shorter.

## Debug helper

### _Void_ dump()

Dumps complete registry using `var_dump()`, so beware of using this in production!
