# Classes to use for icons

You can find all currently available classes in the backend here:

[Overview of provided CSS classes](http://blackcat-cms.org/css_classes_freshcat/index.html)


Those icons are provided within a webfont, so you are able to modify them simply by css.
You can use them on any element by adding the class "icon-XXX" to the element
```html
<a href="link" class="icon-globe">This is a link</a>
<button type="submit" class="icon-wrench">This is a button</button>
```
If you like to change the color, size or position of the icon, use the backend.css in your module.

There are two possibilities.

Change the icon and the element
```css
element {
	font-size: 2em;
	font-color: red;
}
```
Change the icon only by using the pseudo :before
```css
element:before {
	font-size: 2em;
	font-color: red;
}
```