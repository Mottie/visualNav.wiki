Wiki Pages: [Home](https://github.com/Mottie/visualNav/wiki) | [Setup](https://github.com/Mottie/visualNav/wiki/Setup) | [Options](https://github.com/Mottie/visualNav/wiki/Options) | [Methods](https://github.com/Mottie/visualNav/wiki/Methods) | 
[Log](https://github.com/Mottie/visualNav/wiki/Log)

##Default setup

###CSS (minimal setup)

        /* side menu with visualNav */
        #sidemenu { position: fixed; top: 50px; left: 20px; background: #444; width: 120px; }
        #sidemenu ul { list-style-type: none; margin: 0; padding: 0; }
        #sidemenu li { margin: 5px; padding: 5px; width: 100px; text-align: center; border: transparent 1px solid; }
        #sidemenu li.selected { background: #555; }
        #sidemenu li.inView   { border-color: #111; }
        #sidemenu a { text-decoration: none; color: #bbbbff; }
        #sidemenu a:hover { color: #fff; }

        /* main content */
        .content { 
          min-width: 500px;
          background: #363636;
          border: #555 1px solid;
          margin: 10px 75px 50px 175px;
          padding: 10px;
        }

###HTML

        <!-- visualNav default menu -->
        <div id="sidemenu">
          <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#work">Work</a></li>
            <li><a href="#contact">Contact</a></li>
          </ul>
        </div>

        <!-- main contents -->
        <div>

          <div id="home" class="content">
            <h2>Home</h2>
            Home Content Here...
            <!-- optional links -->
            Go to: <a href="#home" class="visualNav">Home</a> | <a href="#work" class="visualNav">Work</a> | <a href="#contact" class="visualNav">Contact</a> 
          </div>

          <div id="work" class="content">
            <h2>Work</h2>
            Work Content Here...
            <!-- optional links -->
            Go to: <a href="#home" class="visualNav">Home</a> | <a href="#work" class="visualNav">Work</a> | <a href="#contact" class="visualNav">Contact</a> 
          </div>

          <div id="contact" class="content">
            <h2>Contact</h2>
            Contact Info Here...
            <!-- optional links -->
            Go to: <a href="#home" class="visualNav">Home</a> | <a href="#work" class="visualNav">Work</a> | <a href="#contact" class="visualNav">Contact</a> 
          </div>

        </div>

###Script (default settings shown)

        $(document).ready(function(){
          $('#sidemenu').visualNav({
            link              : 'a',         // add a link class, as necessary (e.g. 'a.menu')
            targetAttr        : 'href',      // added in case you have link = "div" and attribute something like
            selectedAppliedTo : 'li',        // to only apply to the link, use the same value as is in the link option
            contentClass      : 'content',   // content class to get height of the section
            contentLinks      : 'visualNav', // class name of links inside the content that act like the visualNav menu (smooth scroll)
            useHash           : true,        // if true, the location hash will be updated

            // Classes added to items
            inViewClass       : 'inView',    // css class added to items in the viewport
            selectedClass     : 'selected',  // css class applied to menu when a link is selected (highlighted)

            // Appearance
            bottomMargin      : 100,         // margin from the end of the page where the last menu item is used (in case the target is short)
            fitContent        : false,       // If true, the contentClass width will be adjusted to fit the browser window (for horizontal pages).

            // Animation
            animationTime     : 1200                 // time in milliseconds
            easing            : [ 'swing', 'swing' ] // horizontal, vertical easing; it might be best to leave one axis as swing [ 'swing', 'easeInCirc' ]
          });
        });

##Alternate setup

* This side menu uses divs with a title attribute. The value in this attribute can be used to target an Id or a class (which should be unique).
* It is important to note, that this menu will NOT work with javascript disabled, whereas the default one will work.
* Also take note that the links in the content target the class <code>&lt;a href=".contact" class="visualNav"&gt;Contact&lt;/a&gt;</code>. The browser location will not update and bookmarks attempting to target this block will not work.

###CSS (minimal setup)

        /* side menu with visualNav */
        #menu { position: fixed; top: 50px; left: 20px; background: #444; width: 120px; }
        #menu div.link { margin: 5px; padding: 5px; width: 100px; text-align: center; }
        #menu div.selected { background: #555; }

        /* main content */
        .content { min-width: 500px; background: #363636; border: #555 1px solid; margin: 10px 20px 50px 170px; padding: 10px; }

###HTML

        <!-- visualNav menu using divs -->
        <div id="menu">
          <div class="link" title="#Home">Home</div>
          <div class="link" title="#work">Work</div>
          <div class="link" title=".contact">Contact</div>
        </div>

        <!-- main contents -->
        <div>

          <div id="home" class="content">
            <h2>Home</h2>
            Home Content Here...
            <!-- optional links -->
            Go to: <a href="#home" class="visualNav">Home</a> | <a href="#work" class="visualNav">Work</a> | <a href=".contact" class="visualNav">Contact</a> 
          </div>

          <div id="work" class="content">
            <h2>Work</h2>
            Work Content Here...
            <!-- optional links -->
            Go to: <a href="#home" class="visualNav">Home</a> | <a href="#work" class="visualNav">Work</a> | <a href=".contact" class="visualNav">Contact</a> 
          </div>

          <div class="contact content">
            <h2>Contact</h2>
            Contact Info Here...
            <!-- optional links -->
            Go to: <a href="#home" class="visualNav">Home</a> | <a href="#work" class="visualNav">Work</a> | <a href=".contact" class="visualNav">Contact</a> 
          </div>

        </div>

###Script

        $(document).ready(function(){
          $('#menu').visualNav({
            link              : 'div.link', // Add a link class, as necessary
            targetAttr        : 'title',    // added in case you have link = "div" and attribute something like
            selectedAppliedTo : 'div.link'  // to only apply to the link, use the same value as is in the link option
          })
        })