For backward compatibility, we still support the show_menu2 module to create menus. We provide a Dwoo Plugin for use:

    {show_menu( ...SM2 options... )}

The syntax is exactly the same as usual, just use `{show_menu(...)}` instead of `<?php show_menu2(...) ?>`.

In addition, we've created a **Menu Helper class** that makes use of the Page- and the ListBuilder-Helper and supports a list of menu types for easy use. For each type, a Dwoo Plugin is available.

### cat_submenu( _Integer_ <PAGE_ID>[, _Integer_ <DEPTH> )

Creates a submenu for children of page `<PAGE_ID>`. The optional `<DEPTH>` allows to restrict the recurstion depth.

`<DEPTH>` may be a **number**, which means an **absolute depth**. This means, if the level of the given page is '3', and the given depth is '4', exactly one level is shown.

`<DEPTH>` can also be **relative**, for example, '+3'. This means, the depth is always "level of given page PLUS n". (Where n is 3 in this example.)