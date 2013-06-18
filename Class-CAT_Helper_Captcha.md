The Captcha helper supports Securimage and the old WB captchas. At the moment, Securimage is used if

* the module is installed
* GD is available

For backward compatibility, a `captcha.php` is left in `./include/captcha`, but it just includes the new helper and lets it handle the request.