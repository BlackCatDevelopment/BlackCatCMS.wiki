`get_page_headers()` completely replaces the old method `register_frontend_modfiles()`. It is defined in `./framework/functions.php`.

Include this call in the `<head>`-part of the template:

    <html>
        <head>
        <?php get_page_headers(); ?>
        ...more...
        </head>
        <body>
        ...
        </body>
    </html>

For Backend templates, use:

    {get_page_headers( "backend", true, "$section_name")}

There's no need to add different calls ('css','jquery',...) as with the old `register_frontend_modfiles()`.

The function is downward compatible and automatically loads the following files of all modules used on a page (if exist):

## CSS files

    <Module>/frontend.css (media: all)
    <Module>/css/frontend.css (media: all)
    <Module>/frontend_print.css (media: print)
    <Module>/css/frontend_print.css (media: print)
    <Template>/<PAGE_ID>.css (media: all)
    <Template>/css/<PAGE_ID>.css (media: all)
    <pages_directory>/<PAGE_ID>.css (media: all)
    <pages_directory>/css/<PAGE_ID>.css (media: all)

## JavaScript files

    <Module>/frontend.js
    <Module>/js/frontend.js
    <Template>/frontend.js
    <Template>/js/frontend.js
    <pages_directory>/frontend.js
    <pages_directory>/js/frontend.js
    droplets/js/mdcr.js

In addition, every module may deliver a configuration file `headers.inc.php` to define additional header info.

Note: The variable _$current_section_ is set automatically and contains the ID of the current section.
