The Captcha helper supports Securimage and the old WB captchas. At the moment, Securimage is used if

* the module is installed
* GD is available

For backward compatibility, a `captcha.php` is left in `./include/captcha`, but it just includes the new helper and lets it handle the request.

# Methods

## _String_ show( _String_ $action, _String_ $style, _String_ $sec_id )

Show a captcha. The params are only used for the old WB-Style-Captchas. To configure Securimage, patch the `view.php` located in `./modules/lib_securimage.`

## _Boolean_ check()

Check the captcha.