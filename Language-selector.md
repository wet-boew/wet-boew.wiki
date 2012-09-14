<p align="right">''[[ Sélecteur de langue | français]]''</p>

This component provides ASP, Javascript, Perl, and PHP approaches for automatically linking to different language versions of the current page.

__TOC__

==Overview==
'''Project lead:''' Jeff Gordon ([[@jeffdavidgordon | https://github.com/jeffdavidgordon]])

===Rationale===

===Benefits===
* Simplifies Web page maintenance by eliminating the need to hard code language links
* Conforms to WCAG 2.0 AA

===Recommended usage===
* Linking to different language versions of the current page 

==Implementation==
* Modify the language link so it targets the server-side script. The language selector scripts rely on the HTTP_REFERER value but you can append the current URL to the query string when calling the script to improve accuracy:
<pre>http://www.gc.ca/cgi-bin/lang?http://www.gc.ca/index-eng.htm</pre>
* To enable secondary jQuery support, add '''class="wet-boew-langselect"''' to the language link.
<pre><li id="gcwu-gcnb-lang"><a class="wet-boew-langselect" href="langselect/lang.php" lang="fr">Français</a></li></pre>

==Development==
* what do developers need to know?

==Known Issues==
* Some browsers can be configured to block the HTTP_REFERER value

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