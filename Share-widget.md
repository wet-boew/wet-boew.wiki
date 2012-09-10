<p align="right">''[[Gadget de partage | français]]''</p>

This feature facilitates sharing web content on social media platforms.

==Background==
'''Project Lead:''' Paul Jackson ([[@pjackson28 | https://github.com/pjackson28]])

<pre style="color:red">
Some content from [[here | http://wet-boew.github.com/wet-boew/demos/share/share-eng.html ]] put below.  Please review and edit and include examples below.
</pre>

==Description==


===Rationale===
Having a share widget on your site enables users to quickly share content with their networks, hence increasing the reach of your website. This increase in reach comes at very minimal cost as all it requires is the inclusion of a share widget somewhere on your page.

====Use when====
Use on specific content that you want users to share or that users would find useful to share with others via their social media outlets. Use the filtered version if you want to target certain platforms, for example, if your research indicates that your target audience tends to use one or a few platforms over others.

Rather than automatically including the share button on every page of your site, think about users and when and where they may want to take a call to action to digg, share, tweet or follow. A well designed site will facilitate a 'frictionless' experience for the user where they would otherwise have to copy and paste. (Source).

====Do not use when====
*The page does not contain useful content (i.e.: Splash page)
*The page does not have a unique URL. Sharing the page would send people to a different page if users clicked on the shared link.
*Automatically on every page. 


==Implementation==
* how does a user implement this 
* [[working example | http://wet-boew.github.com/wet-boew/demos/share/share-eng.html ]]


===Parameters/Options===

====First Parameter/Option====
* description of parameter
** range of excepted values
** properties
** when do we use this parameter
** etc.


* Filter the social media sites that appear in the share widget by using the following code in settings.js:

var wet_boew_share = {
   sites : ['del.icio.us', 'digg', 'facebook', 'google', 'linkedin', 'reddit', 'stumbleupon', 'twitter', 'yahoobuzz']
};

[[Working example with sites filtered http://wet-boew.github.com/wet-boew/demos/share/share-filtered-eng.html]]

====Second Parameter====

The sites can also be filtered on a page-by-page basis with the data-wet-boew attribute:

<div class="wet-boew-share" data-wet-boew="{sites:['digg','facebook','twitter']}"></div> 

====... Parameter====

==Development==
* what do developers need to know?

==Known Issues==
A disclaimer may need to be added in the Terms and conditions section of government websites using the share widget. Details to follow. 

==Future==
* what are the plans for this?
** proposed changes
** whats under-development
** etc...

==Version History==
* description
* link to project commit descriptions

==Related Pages==
* list of other pages inside wiki that are related to this article

==References==
* list of external links relevant to this article