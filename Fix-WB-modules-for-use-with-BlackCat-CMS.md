Most modules should work without any changes, but sometimes there are some layout caveats. In this case, one can make use of the fact that BlackCat CMS loads CSS files from `css` subfolder while WB does not.

Just add a folder `css` to the module and place a `backend.css` (for backend layout fixes) and/or `frontend.css` (for frontend layout fixes) here. Add the CSS fixes to that files. In result, the fixes will work for BlackCat CMS, while WB will be left untouched.

This will work for backend/frontend.js, too. :)