Comparison:

| WB  | BC |
| ------------- | ------------- |
| jQuery Core v1.8.3 | jQuery Core v2.1.1 |
| jQuery UI v1.9.2 | jQuery UI v1.10.4 |
| UI Plugins in separate files | UI Plugins in one file |

# FAQ

## Is lib_jquery compatible with LibraryAdmin?

No, because the UI plugins are no longer located in separate files. 

## How can I upload/install jQuery Plugins?

Use the Admin Tool "jQuery Plugin Manager" that is shipped with the BC Core.

## Can I use the WB version of lib_query?

You could, but you shouldn't. The BlackCat FreshCat Backend Theme uses jQuery and the UI and may not work anymore with the old version of lib_jquery.

## Why don't you update the WB version?

Lots of plugins still have problems with jQuery Core >= 1.9, so I think it's better not to change it.