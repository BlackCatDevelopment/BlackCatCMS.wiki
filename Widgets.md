For now, Widgets are only supported in the Backend. They are shown on the Dashboard.

**Please note:** At the moment, there is no way to sort or hide the widgets or set permissions. This will be added later.

## How to add a widget

The Widget helper looks for widgets using these conventions:

* a file called `widget.php` located directly in `./modules/<moduledir>`
* any files located in `./modules/<moduledir>/widgets`

For an example widget, see `./modules/blackcat/widget.php`.