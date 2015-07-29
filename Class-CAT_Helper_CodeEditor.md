Please note: This class is available since BlackCat CMS v1.2!

This class creates an abstraction layer between the CMS and additional syntax highlighters like EditArea, ACE or Codemirror.

# Synopsis

CAT_Helper_CodeEditor::getEditor($name, $id, $content, $width=NULL, $height=NULL, $print=true)

# Params

* $name   
    Name for the Editor-Element (textarea in most cases)
* $id   
    ID for the Editor-Element
* $content   
    Initial content
* $width   
    Optional width, default is defined by the editor class, 100% in most cases
* $height   
    Optional height, default is defined by the editor class, 350px in most cases
* $print   
    Wether to print (`echo`) or not