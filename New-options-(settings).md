There are some new options that can be found in the Backend under "Settings".

**System settings -> Maintenance mode**

Lets you set the whole page offline while doing something in the background. You can create and select a page to be shown while your site is unreachable. All calls will be forwarded to that page.

**User settings -> "Allow mail address as login name"**

When the user login name is validated, the '@' symbol is forbidden by default. If you set this option to "enabled", using a mail address as login name will be allowed. In this case, no min. and max. username lengths will be checked to avoid problems with quite long mail addresses.

**Mailer settings -> "Mailer library"

Only available if more than one library is installed. At the moment, we support PHPMailer and Swift library.

**Security settings -> "Disable user accounts when max login attempts is reached"**

If this option is enabled, the user account will be deactivated if a user has attempted to login too many times. Please not that the only way to re-activate this account is by an admin!

**Security settings -> "Use csrf-magic to protect forms (frontend only)"**

We use a nice little library to add some CSRF protection to forms in the backend. If you wish to use this for your frontend forms too, enable this setting. Please note that this feature requires cookies.

**Security settings -> "Defer executing csrf_check() until manual call"**

This is an option of the csrf-magic library that may help if you have problems using it in the frontend. In fact, using csrf-magic in the frontend is not tested yet.