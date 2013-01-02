<p align="right">''[[ Thème de la BOEW | français]]''</p>

The WET theme was developed to provide an example implementation of the Base theme. 

__TOC__

==Overview==
'''Project lead:''' Chad Farquharson ([[@cfarquharson | https://github.com/cfarquharson]])

===Description===
The WET theme was developed to meet the principles of the Standard on Web Usability.

* [http://wet-boew.github.com/wet-boew/demos/theme-wet-boew/index-eng.html All working examples]
* [http://wet-boew.github.com/wet-boew/demos/theme-wet-boew/cont-sitemenu-eng.html Working example with mega menu]
* [http://wet-boew.github.com/wet-boew/demos/theme-wet-boew/cont-secnav1-sitemenu-eng.html Working example with mega menu and optional vertical menu (secondary navigation version 1)]
* [http://wet-boew.github.com/wet-boew/demos/theme-wet-boew/cont-secnav2-sitemenu-eng.html Working example with mega menu and optional vertical menu (secondary navigation version 2)]

===Benefits===
* Top tasks have been tested with users: contact us, search, return to home page, learn about us, stay connected through social media, navigate the site, read the terms and conditions, and toggling to the users official language of choice.
* Conforms to the Standard on Web Accessibility and meets the principles of the Standard on Web Usability 
* Conforms to WCAG 2.0 AA 
* Responsive design that includes both mobile and desktop views
* Uses HTML5 semantic elements and WAI-ARIA to enhance accessibility
* Groups most of the navigation after the content area 
* Validates to HTML5 and is XML conformant

===Recommended usage===

====Use When====
* This theme can be used to build additional themes for the Web Experience Toolkit.

====Do Not Use When====
* This theme should not be used as is, it should only be used as a template for another theme.

====Appearance====
The theme adapts the Web Experience Toolkit core framework for use on other sites.

====Content====
Content should focus on users' top tasks. Users tend to navigate through the content area first and then to the menus. They are looking for keywords that will help them meet their information need. Write in active voice and use verbs. Users will often scan the information looking for things that stand out - like links. Each link must be descriptive and representative of the content to which it leads. This is especially pronounced when users are accessing the site via a mobile device. 

==Implementation==
=== General instructions ===
# Use the '''\theme-wet-boew\&#42;.html''' files to create your Web pages.
# '''Optional:''' Create and install one or more new CSS files (will be used for custom CSS)
# '''Optional:''' Create link(s) to the new CSS file(s) in between the following comments:
<pre>
< !-- CustomScriptsCSSStart -->
< !-- CustomScriptsCSSEnd -->
</pre>
# Correct all '''&#42;.css''', '''&#42;.js''', and '''&#42;.gif''' file paths referenced in the installed '''&#42;.html''' files
# Replace the page title (in between '''&lt;title&gt;''' and '''&lt;/title&gt;,'''), the site title, and the content title (in between '''&lt;h1 id="wb-cont"&gt;''' and '''&lt;/h1&gt;''') 
# Replace the metadata values 

=== Content page-specific instructions (cont&#42;.html) ===
# Correct the menu bar links or [http://wet-boew.github.com/wet-boew/demos/theme-wet-boew/cont-eng.html remove the menu bar]
# Correct the mega menu links or [http://wet-boew.github.com/wet-boew/demos/menubar/hsitenavbar-eng.html remove the mega menus]
# Correct the '''English/français''' link or remove those links
# '''Optional:''' Implement either [http://wet-boew.github.com/wet-boew/demos/theme-wet-boew/cont-secnav1-eng.html secondary navigation version 1] or [http://wet-boew.github.com/wet-boew/demos/theme-wet-boew/cont-secnav2-eng.html secondary navigation version 2]
# Correct the site title
# Correct the search field
# Correct the breadcrumb links or remove the breadcrumb
# Correct the site footer links
# Correct the '''Date modified/Date de modification'''

==Examples==
* [http://wet-boew.github.com/wet-boew/demos/theme-wet-boew/index-eng.html English working examples]
* [http://wet-boew.github.com/wet-boew/demos/theme-wet-boew/index-fra.html French working examples]

==Development==
The code for the WET theme is located in several places within the '''source''' folder of WET:
* [[theme-wet-boew/js/theme.js | https://github.com/wet-boew/wet-boew/blob/master/src/theme-wet-boew/js/theme.js]] - contains the JavaScript code for the WET theme
* [[theme-wet-boew/sass/theme.scss | https://github.com/wet-boew/wet-boew/blob/master/src/theme-wet-boew/sass/theme.scss]] - contains the CSS for the WET theme content pages
* [[theme-wet-boew/sass/theme-ie.scss | https://github.com/wet-boew/wet-boew/blob/master/src/theme-wet-boew/sass/theme-ie.scss]] - contains the IE7/8-specific CSS for the WET theme content pages
* [[theme-wet-boew/sass/includes/ | https://github.com/wet-boew/wet-boew/blob/master/src/theme-wet-boew/sass/includes/]] - contains the include files for building the CSS files for the WET theme
* [[theme-wet-boew/jquery.mobile/jquery.mobile.theme.css | https://github.com/wet-boew/wet-boew/blob/master/src/theme-wet-boew/jquery.mobile/jquery.mobile.theme.css]] - contains the jQuery Mobile specific CSS for the WET theme
* [[theme-wet-boew/images/ | https://github.com/wet-boew/wet-boew/blob/master/src/theme-wet-boew/images/]] - contains the images for the WET theme
* [[theme-wet-boew/jquery.mobile/images/ | https://github.com/wet-boew/wet-boew/blob/master/src/theme-wet-boew/jquery.mobile/images/]] - contains the jQuery Mobile specific images for the WET theme

==Known Issues==
* CSS styling will not be entirely consistent across all browsers since many of them will interpret CSS syntax differently. 
* Usability testing is required on the [http://wet-boew.github.com/wet-boew/demos/grids/grid-base-eng.html styles in the CSS grid system].

==Version History==
* [https://github.com/wet-boew/wet-boew/commits/master/src/theme-wet-boew/js/theme.js Theme.js] 
* [https://github.com/wet-boew/wet-boew/commits/master/src/theme-wet-boew/sass/theme.scss Theme.scss] 
* [https://github.com/wet-boew/wet-boew/commits/master/src/theme-wet-boew/sass/theme-ie.scss Theme-ie.scss] 
* [https://github.com/wet-boew/wet-boew/commits/master/src/theme-wet-boew/jquery.mobile/jquery.mobile.theme.css Jquery.mobile.theme.css] 

===Related Documentation===
* [[ Menu-bar | Menu bar]]
* [[ Mega-menu | Mega menu ]]
* [[ Vertical-menu | Vertical menu ]]