<p align="right">''[[ Mise en surbrillance de texte | français]]''</p>

Syntax highlighting of source code snippets in an html page using [http://code.google.com/p/google-code-prettify/ google-code-prettify].

__TOC__

==Overview==
'''Project lead:''' Paul Jackson ([[@pjackson28 | https://github.com/pjackson28]])

===Rationale===

==Implementation==
# Apply '''class="wet-boew-prettify"''' to an element on the page to load the component (once per page).
# Apply '''class="prettyprint"''' to a pre or code element to apply syntax highlighting. Alternatively use '''class="wet-boew-prettify all-pre"''' to apply syntax highlighting to all pre elements on the page.
# Apply '''class="linenums"''' to a pre or code element to add lign numbers. Alternatively use '''class="wet-boew-prettify linenums"''' to all applicable pre elements. Specify the starting number by adding '''linenums:#''' before '''linenums'''.
# Add extra language support by using '''class="wet-boew-prettify lang-*"''' (e.g., '''class="wet-boew-prettify lang-css"''') and applying '''class="lang-*"''' to each applicable '''pre''' or '''code''' element.

==Development==
* what do developers need to know?

==Known Issues==
* Does not help the user to reach the highlighted words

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