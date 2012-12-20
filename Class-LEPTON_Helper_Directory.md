This class contains convenience methods for directory and file handling.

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

$dir->scanDirectory( ''String'' $dir[, ''Boolean'' $with_files[, ''Boolean'' $files_only[, ''String'' $remove_prefix[, ''Array'' $suffixes [, ''Array'' $skip_dirs ]]]]] )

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

Wird verwendet, wenn der Parameter $remove_prefix nicht angegeben wird; Default: leer
Synopsis

$dir->setPrefix( '/path/to/remove' );

$dir->setRecursion()

Bestimmt, ob scanDirectory() rekursiv arbeitet (true) oder nicht (false); Default: true
Synopsis

$dir->setRecursion(false);

$dir->setSkipDirs()

Setzt die Liste der Verzeichnisse, die übersprungen werden, wenn der Parameter $skip_dirs weggelassen wird; Default: leer (leeres Array)
Synopsis

$dir->setSkipDirs( array( '/abs/path/to/languages' ) );

$dir->setSkipFiles($files)

Setzt die Liste der Dateien, die übersprungen werden, wenn der Parameter $skip_files weggelassen wird. Default: leer (leeres Array)
$dir->setSuffixFilter()

Wird verwendet, wenn der Paramter $suffixes weggelassen wird; Default: leer (leeres Array)
Synopsis

$dir->setSuffixFilter( array( 'lte', 'php', 'htt' ) );

$dir->removeDirectory()

Löscht ein Verzeichnis rekursiv, das heißt, alle Dateien und Unterverzeichnisse. (!!!)
Synopsis

$dir->removeDirectory( ''String'' $path )

$dir->is_world_writable()

Prüft, ob das angegeben Verzeichnis "world writable" ist. Die Methode sollte etwas zuverlässiger sein als die Standard-Methode is_writable() (diese hat einige bekannte Probleme mit Windows ACLs). Gibt true oder false zurück.
Synopsis

$dir->is_world_writable( ''String'' $path )