Wiki Pages: [Home](https://github.com/Mottie/visualNav/wiki) | [Setup](https://github.com/Mottie/visualNav/wiki/Setup) | [Options](https://github.com/Mottie/visualNav/wiki/Options) | [Methods](https://github.com/Mottie/visualNav/wiki/Methods) | 
[Log](https://github.com/Mottie/visualNav/wiki/Log)

##Options

### Plugin function options

* <code>link</code>
    * The script will target this element in the visualNav menu.
    * Default is 'a', but if you have submenus you can target the main menu link with a specific class 'a.menu'.

* <code>targetAttr</code>
    * The link option (above) attribute will contain the main content ID (or class for non-link HTML).
    * Default is 'href' for the 'a' which should only contain a content ID (e.g. "#Home"), because using a non-hash (#) will break the browser targeting from the location bar.
    * For non 'a' links, you can use content ID or content class (which should still be unique).. e.g. "#Home" or ".contact".

* <code>selectedAppliedTo</code>
    * The <code>inViewClass</code> and <code>selectedClass</code> classes are applied to this element. The script uses this option to target, because you cannot target a parent class with CSS (the 'li' contains the 'a').
    * Default value is 'li' which is the HTML element that contains the link 'a'.
    * If you want to target the link only, then use the same value as is in the link option (e.g. 'a').

* <code>contentClass</code>
    * Each block of main content (not the visualNav menu) should be wrapped. This option targets the class of the wrapper because the script needs to determine the height of the content to best update the menu.
    * Default value is 'content'.

* <code>contentLinks</code>
    * The plugin will find Links anywhere on the page with this class. These links will act like the menu and smooth scroll to the matching section.
    * Default value is 'visualNav'.

* <code>useHash</code>
    * If true, the hash of the currently displayed content block will be added to the page url (e.g. #home will be added to teh url if the Home content block is currently displayed).
    * This only works when interacting with the menu or links tied to the menu. Manually scrolling the page will no update the hash.
    * Default value is 'true'.

###Menu classes

* <code>inViewClass</code>
    * This class is applied to the visualNav menu to all "in viewport" elements (margin adjusted, see <code>bottomMargin</code> below for details).
    * Default value is 'inView'.

* <code>selectedClass</code>
    * This class is applied to the visualNav menu to the current content.
    * Default value is 'selected'.

###Appearance

* <code>bottomMargin</code>

     ![Layout Image](http://mottie.github.com/visualNav/images/visualNav2Layout.jpg)

    * This value is the height in pixels measured from the bottom of each main content block (see image above).
    * When the <code>bottomMargin</code> of a block hits the top of the viewport, that block is then considered out of the view port. Then the next content block is set as "selected" and the visualNav menu updates to show that one as current.
    * In the last block (contacts in this demo), when the top edge of the <code>bottomMargin</code> hits the bottom of the viewport, the visualNav menu switches to the last item. To state this another way, when the <code>bottomMargin</code> of the last block comes into view, the menu selects it.
    * In the image above, you can see the <code>bottomMargin</code> of the "Projects" block is just above the viewport. The visualNav menu updated to show that the "About" block is now the current block. If you continue scrolling and the <code>bottomMargin</code> of the "Contacts" block gets to the same point as the "Contacts" title (seen in the image), then the menu will update to show "Contacts" as selected.
    * Default value is 100 (pixels).

* <code>fitContent</code>
    * If true, the contentClass width will be adjusted to fit inside the viewable browser window (for horizontal pages).
    * To change the left and right margin, adjust the <code>contentClass</code> css  left and right margin (e.g. the demo ".content" css margin is set as follows: "margin: 10px 75px 50px 175px;")
    * Default value is 'false'.

###Animation

* <code>animationTime</code>
    * The animation time is the time in milliseconds that the menu will scroll to the selected section.
    * Default value is 1200 (milliseconds).

* <code>easing</code>
    * You can set both the horizontal and vertical easing in this option (jQuery version 1.4+).
    * The first part of the array is applied to the horizontal movement and the second variable is applied to the vertical movement.
    * Include the easing plugin or jQuery UI if you plan to use anything other than 'swing' or 'linear'.
    * Default value is "[ 'swing', 'swing' ]".
