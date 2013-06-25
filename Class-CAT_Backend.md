The class CAT_Backend replaces the class.admin.php, which is still there to keep backward compatibility with Website Baker and LEPTON, but uses CAT_Backend internally.

# Methods

## _Object_ getInstance( _String_ $section_name, _String_ $section_permission, _Boolean_ $auto_header, _Boolean_ $auto_auth )

**Please note:** This will may change until release!

## _Boolean_ get_link_permission($title)

Always returns `true` at the moment.

## _Void_ print_header()

Prints out Backend header.

## _Void_ print_footer()

Prints out Backend footer.

## print_error( _String_ $message, _String_ $redirect = 'index.php', _Boolean_ $auto_footer = true )

Calls `CAT_Object::printError()` to print an error page.

## print_success( _String_ $message, _String_ $redirect = 'index.php', _Boolean_ $auto_footer = true )

Calls `CAT_Object::printMsg()` to print a success page.

## _Boolean_ isBackend()

Returns `true` if the user is in backend context.