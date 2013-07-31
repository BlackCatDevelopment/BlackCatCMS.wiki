BlackCat CMS comes with a Registry class to set and retrieve global "constants". It's preferred to use it's methods instead of setting constants using `define()`.

See [CAT_Registry](https://github.com/webbird/LEPTON_2_BlackCat/wiki/Class-CAT_Registry) for more details.

# Set globals

    CAT_Registry::set('<constant>', '<value>')

or

    CAT_Registry::define('<constant>', '<value>')

The difference is that `CAT_Registry::define()` creates a constant (like PHP `define()`), while `CAT_Registry::set()` does not by default.

# Get (retrieve) globals

    CAT_Registry::get($key)

# Get (retrieve) globals and check for value type

    CAT_Registry::get($key, 'numeric')

Uses 'is_numeric' to check the value. So, for example, if the value is a string, `get()` will return NULL, because it's not of the required type.

# Get (retrieve) globals with default values

    CAT_Registry::get($key, NULL, 'default value');

# Check if a global exists

    CAT_Registry::defined($key)

or
    CAT_Registry::exists($key)

`CAT_Registry::defined($key)` is a convenience method that uses `CAT_Registry::exists($key)` internally. 

# Allow or disallow NULL values

    CAT_Registry::exists($key,false)

will return `false` if the key is set, but value is NULL. By default, NULL values are treated as valid values.

# Dump all globals

    CAT_Registry::dump()