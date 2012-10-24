Wiki Pages: [Home](https://github.com/Mottie/visualNav/wiki) | [Setup](https://github.com/Mottie/visualNav/wiki/Setup) | [Options](https://github.com/Mottie/visualNav/wiki/Options) | [Methods](https://github.com/Mottie/visualNav/wiki/Methods) | 
[Log](https://github.com/Mottie/visualNav/wiki/Log)

## Methods

* Targets for this method can be either an ID ("#") or class ("."). The string must start with either of these before it will work.
* You can set the selected menu item (smooth scroll to the block) using any of the following methods:

    ```javascript
    // '#blog' can be any ID on the page
    $('#menu').visualNav('#blog');

    // or use
    $('#menu').data('visualNav').animate('#blog');

    // or use
    $('#menu').getvisualNav().animate('#blog');
    ```

* A class can also be used, if more than one object is included in the class, the first one will be targeted.

    ```javascript
    // '.content' is the class of the content block - this targets first content block
    $('#menu').visualNav('.content:first');

    // targets fourth (zero based index) content block
    $('#menu').visualNav('.content:eq(3)');

    // Target any object with a class as well. In the demo, you can target the second image caption as follows:
    $('#menu').visualNav('.test-link:last'); // targets last image link
    ```