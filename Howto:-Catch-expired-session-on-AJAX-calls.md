If a user gets logged out due to expired session, AJAX calls may get invalid data. To handle this, just use the **global error handler** the Freshcat Backend theme defines in `general.js`. If it finds some HTML containing the login form (checking for ID 'fc_login_form'), it will automatically forward the user to the login page.

If you need to have your own error handler, add this code before or after your own error handling to forward the user to the login page:

    location.href = CAT_ADMIN_URL + '/login/index.php';
