For backward compatibility, we still support the show_menu2 module to create menus. We provide a Dwoo Plugin for using SM2:

    {show_menu( ...SM2 options... )}

The syntax is exactly the same as usual, just use `{show_menu(...)}` instead of `<?php show_menu2(...) ?>`.

In addition, we've created a **Menu Helper class** that makes use of the Page- and the ListBuilder-Helpers and supports a list of menu types for easy use. For each type, a Dwoo Plugin is available.

### cat_submenu( _Integer_ `<PAGE_ID>`[, _Integer_ `<DEPTH>` ] )

Template markup: `{cat_submenu(n)}` (where `n` is the page number of the parent page)

Creates a submenu of children of page `<PAGE_ID>`. The parent page itself is not in the menu. 
The optional `<DEPTH>` allows to restrict the recursion depth.

`<DEPTH>` may be a **number**, which means an **absolute depth**. This means, if the level of the given page is '3', and the given depth is '4', exactly one level is shown.

`<DEPTH>` can also be **relative**, for example, '+3'. This means, the depth is always "level of given page PLUS n". (Where n is 3 in this example.)

### cat_siblingsmenu( _Integer_ `<PAGE_ID>` )

Template markup: `{cat_siblingsmenu(n)}` (where `n` is the page number of the page)

Creates a menu of siblings of the given `<PAGE_ID>`, including the page itself.

### OPTIONS

If you need to change any options, for example, the CSS class for the current item, just add them as a list of comma separated options like this:

`{cat_siblingsmenu(1, current: current_page_item)}`

A list of available options will be added later.