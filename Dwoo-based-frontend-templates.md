We are using Dwoo as our default template engine. It is quite easy to move from the old PHPlib templates used in WebsiteBaker to the new Dwoo engine.

Instead of direct function calls, for example
    `page_content()`
or
    `<?php page_content() ?>`
use
    `{page_content()}`
without the `<?php ?>`. So, just add `{}` to the function call and remove `<?php ?>` and you're done.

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

## Default frontend login form

    <form action="{$CAT_URL}/account/login.php" method="post">
      <input type="hidden" name="username_fieldname" value="{$username_fieldname}" />
      <input type="hidden" name="password_fieldname" value="{$password_fieldname}" />
      <input type="hidden" name="redirect" value="{$redirect_url}" />
      <fieldset class="account_form">
        <legend class="account_legend">{translate('Login')}</legend>
        {if $message}<div class="account_message">{$message}</div>{/if}
        <label class="account_label" for="{$username_fieldname}">{translate('Username')}:</label>
          <input type="text" class="account_input" name="{$username_fieldname}" id="{$username_fieldname}" maxlength="30" /><br />
          <script type="text/javascript">
        	var ref= document.getElementById("{$username_fieldname}");
        	if (ref) ref.focus();
          </script>
        <label class="account_label" for="{$password_fieldname}">{translate('Password')}:</label>
          <input type="password" class="account_input" name="{$password_fieldname}" id="{$password_fieldname}" maxlength="30" /><br />
        <input type="submit" class="account_button" name="submit" value="{translate('Login')}"  />
    	<input type="reset" class="account_button" name="reset" value="{translate('Reset')}"  />
      </fieldset>
    </form><br />

    <a href="{$CAT_URL}/account/forgot.php">{translate('Forgot your details?')}</a>