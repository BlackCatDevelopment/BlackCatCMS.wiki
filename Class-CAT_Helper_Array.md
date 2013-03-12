Convenience methods for array handling.

## $arr->ArraySort( Array, Index )

For sorting multi-dimensional arrays. Code based on sort2d().

### Synopsis

`ArraySort( Array $array, String $index[, String $order[, Boolean $natsort[, Boolean $case_sensitive ] ] ] );`

### Params

* $array   
    Array to sort
* $index   
    Element to sort
* $order (optional)   
    Sort order ('asc' (Default) oder 'desc')
* $natsort (optional)   
    Use natsort() (true) or not (false); Default: false
* $case_sensitive (optional)
    Enable case sensitive sort; Default: false

## ArrayUniqueRecursive()

Removes duplicate items from multi-dimensional array.

### Synopsis

`ArrayUniqueRecursive( Array $array );`
 
## Usage example

    $langs  = CAT_Helper_Array::getInstance()->ArraySort( $browser_langs, 'qual', 'desc', true );
