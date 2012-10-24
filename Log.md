Wiki Pages: [Home](https://github.com/Mottie/visualNav/wiki) | [Setup](https://github.com/Mottie/visualNav/wiki/Setup) | [Options](https://github.com/Mottie/visualNav/wiki/Options) | [Methods](https://github.com/Mottie/visualNav/wiki/Methods) | 
[Log](https://github.com/Mottie/visualNav/wiki/Log)

## Change Log

### Version 2.3

* Added an `externalLinks` option:
  * This option contains the class name applied to links within the navigation menu which are ignored by this plugin.
  * Use it for external page links or popups, as needed.
  * The default value is `"external"`.
* Added a Bootstrap demo.
* Changed the HTML basic layout to include a inner content wrapper
  * This inner wrapper now has the styling applied to it - border, background, padding, etc.
  * The outer "content" wrapper provides the margins to allow for a side menu or top menu (like Bootstrap) and keep the content in view, not under the menu.

### Version 2.2

* visualNav updated to work with horizontal and/or vertical page layouts.
* Added a second demo to show the menu working with both horizontal and vertical content.
* Added <code>useHash</code> option that turns on (true, default setting) or off (false) the updating of the hash in the url.
* Added <code>fitContent</code> option that resizes the content when true (false by default). For use when horizontal content is present.
* Added <code>easing</code> option which adds easing to horizontal and/or vertical scrolling.
* Added animation to reposition the content on initial load if a hash tag is present.
* Fixed a bug where links contained in the menu wrapper, but not inside the menu wouldn't work - see link to other demo (in the demo) to see what I mean.

### Version 2.1.1

* Updated demo page to include a play/stop slideshow button. I decided to add the code to the "index.html" page instead of to the plugin core because I wasn't sure if this functionality is really necessary. Get the code above or by viewing the demo page source.
* Corrected some grammar in the documentation.

### Version 2.1

* Added <code>contentLinks</code> option that targets elements on the page (e.g. links). These links will smooth scroll to the targeted ID (any ID on the page) just like the menu.
* Added a new Method to control the script without using a link. All you need to do is call the script with the section ID with either method described above.
* This new Method will allow you to smoothly scroll to any ID on the page.
* Changed <code>contentClass</code> value from '.content' to 'content'. It shouldn't have had the period in front in the first place.

### Version 2.0.1

* Removed required anchor (<code>a</code>) before the content block - changed base HTML. The script now targets the content block.

### Version 2.0

* Added <code>inViewClass</code> option which is applied to the menu for all content that is in view (margin adjusted).
* Added <code>contentClass</code> option which targets the main page content divs. This was added to work with a new in viewport algorithm.
* Changed in viewport algorithm - the original version worked fine as long as you didn't use PageUp/PageDown.
* Removed <code>TopRange</code> option.
* Removed <code>topMargin</code> option.

### Version 1.0

* Initial Release