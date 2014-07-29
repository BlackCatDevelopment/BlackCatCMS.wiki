For backward compatibility, we still support the `show_menu2` module to create menus. We provide a Dwoo Plugin for using SM2:

    {show_menu( ...SM2 options... )}

The syntax is exactly the same as usual, just use `{show_menu(...)}` instead of `<?php show_menu2(...) ?>`.

In addition, we've created a **Menu Helper class** that makes use of the Page- and the ListBuilder-Helpers and supports a list of menu types for ease of use. For each type, a Dwoo Plugin is available.

* `cat_breadcrumb( _Int_ <PAGE_ID>[, _Int_ <DEPTH>[, _Bool_ <CURRENT>[, _Array_ <OPTIONS> ] ] ] )`
* `cat_submenu( _Int_ <PAGE_ID>[, _Int_ <DEPTH>[, _Bool_ <CURRENT>[, _Array_ <OPTIONS> ] ] ] )`
* `cat_siblingsmenu( _Int_ <PAGE_ID>[, _Int_ <DEPTH>[, _Bool_ <CURRENT>[, _Array_ <OPTIONS> ] ] ] )`

As you can see, the options are always the same. Options are:

**PAGE_ID**

This is the ID of the page the menu starts with. By default, the ID of the current page will be used.

**DEPTH**

Allows to restrict the recursion depth. Results vary by menu type. (See details below.)

**CURRENT**

Show current page in menu or not. Defaults vary by menu type. 

**OPTIONS**

These are passed to the ListBuilder. Allows to set CSS classes etc.

### Menu tree

This is an example page tree to show what you get using the markups below.

Let's assume we have a menu tree like this:

    + Page1
    + Page2
      + Page2Child1
        + Page2Child1Child1
        + Page2Child1Child2
          + Page2Child1Child2Child1

Current page in all cases is `Page2Child1Child2Child1`

### cat_submenu

Template markup: `{cat_submenu(n)}` (where `n` is the page number of the parent page)

Visible menu tree:

    + Page2
      + Page2Child1
        + Page2Child1Child1
        + Page2Child1Child2
          + Page2Child1Child2Child1

* Creates a submenu of children of page `<PAGE_ID>`
* The parent page itself is **not** in the menu by default. (Set third param to `true` to show the current page. Example: `{cat_submenu(NULL,NULL,true)}`)
* The optional `<DEPTH>` allows to restrict the recursion depth

`<DEPTH>` may be a **number**, which means an **absolute depth**. This means, if the level of the given page is '3', and the given depth is '4', exactly one level is shown.

`<DEPTH>` can also be **relative**, for example, '+3'. This means, the depth is always "level of given page PLUS n". (Where n is 3 in this example.)

### cat_siblingsmenu

Template markup: `{cat_siblingsmenu(n)}` (where `n` is the page number of the page)

Visible menu tree: 

_empty_

(The page `Page2Child1Child2Child1` does not have any siblings)

* Creates a menu of siblings of the given `<PAGE_ID>`
* Includes the current page by default
* The optional `<DEPTH>` is ignored

### cat_breadcrumb

Template markup: `{cat_breadcrumb(n)}` (where `n` is the page number of the page)

Visible menu tree: 

    + Page2
      + Page2Child1
        + Page2Child1Child1
        + Page2Child1Child2
          + Page2Child1Child2Child1

* Creates a trail menu ('path') that includes the complete path from `<PAGE_ID>` to root
* Includes the current page by default
* `<DEPTH>` is the number of levels to show, calculated from **deepest** level (normally, the page itself)

### OPTIONS

If you need to change any options, for example, the CSS class for the current item, just add them as a list of comma separated options like this:

`{cat_siblingsmenu(1, NULL, false, current: current_page_item)}`

Currently supported options are:

* list-class  
    CSS class for the list itself, i.e. the <ul>
* first   
    CSS class for the first item 
* last   
    CSS class for the last item
* child   
    CSS class for items having children
* current   
    CSS class for current item
            'closed'  => 'is_closed_li_class',