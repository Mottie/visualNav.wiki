Wiki Pages: [[Home]] | [[Setup]] | [[Options]] | [[Methods]] | [[Callbacks]] | [[Log]]

## Visual Navigation (visualNav) jQuery Plugin

This plugin allows you to set up an automatically updating menu that highlights the in view content blocks and "current" block, or the block most in view. Originally it was made to only work with vertical layout pages, but it currently works with both horizontal and vertical layouts and a mix of the two (see the [second demo page](http://mottie.github.com/visualNav/horiz-vert.html)).

Note: By default, this plugin does not save the hash changes while scrolling or clicking on the menu. If you would like to save a history, especially on menu click, use a plugin like [jquery-address](https://github.com/asual/jquery-address) or [jquery bbq](https://github.com/cowboy/jquery-bbq), or use the [`pushState()` method](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/Manipulating_the_browser_history#The_pushState()_method) within the [`complete` callback](https://github.com/Mottie/visualNav/wiki/Callbacks#complete-v23).

### Demos

* [Vertical layout](http://mottie.github.com/visualNav/index.html).
* [Horizontal layout](http://mottie.github.com/visualNav/horizontal.html).
* [Horizontal &amp; vertical layout](http://mottie.github.com/visualNav/horiz-vert.html).
* [Section stepper](http://mottie.github.com/visualNav/stepper.html).
* [Bootstrap](http://mottie.github.com/visualNav/bootstrap.html)

### More Demos
* [Playground](http://jsfiddle.net/Mottie/0gxhh1v8/) - feel free to test or try out the plugin options here.
* [Horizontal page](http://jsfiddle.net/Mottie/r9hnz/15/) - depending on your screen width, you will have to adjust the body width in the css.

### More information
* See [my blog](http://wowmotty.blogspot.com/2010/07/visual-navigation.html) entry
* For a full setup example, see [the demo](https://github.com/Mottie/visualNav/blob/master/index.html) source.
