We are using Dwoo as our default template engine. It is quite easy to move from the old PHPlib templates used in WebsiteBaker to the new Dwoo engine.

Instead of direct function calls, for example
    page_content()
or
    <?php page_content() ?>
use
    {page_content()}
without the `<?php ?>`. So, just add {} to the function call and remove `<?php ?>` and you're done.

## Default template header

    <!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
        "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
    <html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en" lang="en">
    <head>
	<meta http-equiv="Content-Type" content="text/html; charset={$DEFAULT_CHARSET}" />
	<meta name="description" content="{page_description()}" />
	<meta name="keywords" content="{page_keywords()}" />
	{get_page_headers()}
	<title>{page_title()}</title>
    </head>