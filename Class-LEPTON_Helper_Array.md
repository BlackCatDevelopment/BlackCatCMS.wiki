Convenience methods for array handling.

## $arr->ArraySort( Array, Index )

For sorting multi-dimensional arrays. Code based on sort2d().

### Synopsis

`ArraySort( _Array_ $array, _String_ $index[, _String_ $order[, _Boolean_ $natsort[, _Boolean_ $case_sensitive ] ] ] );`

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
 
## How to use in modules

    $sorter = new LEPTON_Helper_Array();
    $langs  = $sorter->ArraySort( $browser_langs, 'qual', 'desc', true );

Or:

    $langs = $wb->get_helper('Array')->ArraySort( $browser_langs, 'qual', 'desc', true );