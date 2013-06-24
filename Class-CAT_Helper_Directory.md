This class contains convenience methods for directory and file handling.

# Methods

## Create / Remove

### _Boolean_ createDirectory( _String_ $dir_name, _Optional String_ $dir_mode = OCTAL_DIR_MODE, _Optional Boolean_ $createIndex = false )

Creates directory `$dir_name`. Returns `true` on success, `false` otherwise. If optional param `$createIndex` is set to `true`, an `index.php` file will be created.

### _Boolean_ removeDirectory( _String_ $directory)

Removes `$directory` **with all files and subdirectories!** Returns `true` on success, `false` otherwise.

## Scan / Find


## $dir->getFiles(<Directory>)

Short for `$dir->scanDirectory( $dir, true, true, $remove_prefix )`

### Synopsis

`$dir->getFiles( ''String'' $dir[, ''String'' $remove_prefix ] )`

### Params

See scanDirectory()

## $dir->getPHPFiles(<Directory>)

Short for `$dir->scanDirectory( $dir, true, true, $remove_prefix, array('php') );`

### Synopsis

`$dir->getPHPFiles( ''String'' $dir[, ''String'' $remove_prefix ] )`

### Params

See scanDirectory()

## $dir->getTemplateFiles()

Short for `$dir->scanDirectory( $dir, true, true, $remove_prefix, array('lte','htt','tpl') )`

### Synopsis

`getTemplateFiles( ''String'' $dir[, ''String'' $remove_prefix ] )`

### Params

See scanDirectory()

## $dir->getFilesOlderThan( $time, $dir, $remove_dir = false )

Find files in `$dir` that are older than `$time`, where `$time` is a UNIX timestamp.

## $dir->sanitizePath($path)

Cleans up $path by resolving/removing //, /../ etc.

### Synopsis

`$dir->sanitizePath( ''String'' $path )`

### Params

* $path   
    Path to clean

## $dir->scanDirectory()

Scans directory different ways.

### Synopsis

    $dir->scanDirectory(   
        ''String'' $dir   
        [, ''Boolean'' $with_files[, ''Boolean'' $files_only[, ''String'' $remove_prefix[, ''Array'' $suffixes    
        [, ''Array'' $skip_dirs ]]]]]    
    )`

### Params

* $dir  
    Directory where the Scan begins
* $with_files  
    Get files (true) or just folders (false); default: false
* $files_only  
    Get files only (true); used with $with_files to skip directories; default: false
* $remove_prefix  
    String to remove from results. Default: _empty_
* $suffixes  
    May contain a list of file suffixes to scan for. Only used if $with_files is set to true. Please note: There must not be dots in the suffixes!
* $skip_dirs  
    May contain a list of sub directories that should be skipped.
    Example: array( WB_PATH.'/modules/mymodule/languages' )
    Please note: All paths have to be absolute, NOT relative to $dir!
* $skip_files  
    May contain a list of files to be skipped. Will be compared with PATHINFO_FILENAME
 
## $dir->setPrefix()

Allows to set a default for scanDirectory() param $remove_prefix. Default: _empty_

### Synopsis

`$dir->setPrefix( '/path/to/remove' );`

## $dir->setRecursion()

Allows to activate / de-activate recursion for scanDirectory(). Default: true

### Synopsis

`$dir->setRecursion(false);`

## $dir->setSkipDirs()

Allows to set a default list of directory names to skip. Will be used if $skip_dirs param is empty. Default: _empty_

### Synopsis

`$dir->setSkipDirs( array( '/abs/path/to/languages' ) );`

## $dir->setSkipFiles($files)

Allows to set a default list of files to be skipped. Used if $skip_files param is empty. Default: _empty_

## $dir->setSuffixFilter()

Allows to set a default list of file suffixes. Will be used if $suffixes param is empty. Default: _empty_

### Synopsis

`$dir->setSuffixFilter( array( 'lte', 'php', 'htt' ) );`

## $dir->removeDirectory()

Removes a directory and all sub folders and files. (!!!)

### Synopsis

`$dir->removeDirectory( ''String'' $path )`

## $dir->is_world_writable()

Checks if a directory is "world writable". 

### Synopsis

`$dir->is_world_writable( ''String'' $path )`

