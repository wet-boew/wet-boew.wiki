<p align="right">''[[ Base theme | english]]''</p>

Le thème base a été créé pour donner un modèle pour la création des autres thèmes.

== Vue d’ensemble ==
'''Chef du projet&#160;:''' Paul Jackson ([[@pjackson28 | https://github.com/pjackson28]])

=== Description ===
Le thème base à été créé pour conformer aux principes de la Norme sur la facilité des sites Web.

* [http://wet-boew.github.com/wet-boew/demos/theme-base/index-fra.html Tous exemples pratiques]
* [http://wet-boew.github.com/wet-boew/demos/theme-base/cont-sitemenu-fra.html Exemple pratique avec un mégamenu]
* [http://wet-boew.github.com/wet-boew/demos/theme-base/cont-secnav1-sitemenu-fra.html Exemple pratique avec un mégamenu et un menu vertical facultatif (navigation secondaire version 1)]
* [http://wet-boew.github.com/wet-boew/demos/theme-base/cont-secnav2-sitemenu-fra.html Exemple pratique avec un mégamenu et un menu vertical facultatif (navigation secondaire version 2)]

=== Avantages ===
* Top tasks have been tested with users: contact us, search, return to home page, learn about us, stay connected through social media, navigate the site, read the terms and conditions, and toggling to the users official language of choice.
* Les premières tâches ont été essayées avec les utilisateurs&#160;: contactez-nous, la recherche, retourner à la page d'accueil, à propos de nous, rester connexes par les médias sociaux, naviguer le site, lire les avis, et basculer la langue officielle de choix.
* Conformes à la Norme sur l'accessibilité des sites Web et la Norme sur la facilité d'emploi des sites Web 
* Conformes à WCAG 2.0 AA 
* Conception réactive avec le soutien pour les appareils mobiles et les ordinateurs de table
* Recours aux balises sémantiques HTML5 et à la spécification WAI-ARIA pour accroître l’accessibilité
* Regroupe le gros de la navigation sous le domaine du contenu 
* Conformité aux critères HTML5 et XML

===Utilisation recommandée===
* Fournir la couche de présentation pour les pages Web 

====Use When====
*This theme can be used to build additional themes for the Web Experience Toolkit.

====Do Not Use When====
* This theme should not be used as is, it should only be used as a template for another theme.

====Appearance====
The theme adapts the Web Experience Toolkit core framework for use on other sites.

====Content====
Content should focus on users' top tasks. Users tend to navigate through the content area first and then to the menus. They are looking for keywords that will help them meet their information need. Write in active voice and use verbs. Users will often scan the information looking for things that stand out - like links. Each link must be descriptive and representative of the content to which it leads. This is especially pronounced when users are accessing the site via a mobile device. 

==Implementation==
=== General instructions ===
# Use the '''\theme-base\&#42;.html''' files to create your Web pages.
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
# Correct the menu bar links or [http://wet-boew.github.com/wet-boew/demos/theme-base/cont-eng.html remove the menu bar]
# Correct the mega menu links or [http://wet-boew.github.com/wet-boew/demos/menubar/hsitenavbar-eng.html remove the mega menus]
# Correct the '''English/français''' link or remove those links
# '''Optional:''' Implement either [http://wet-boew.github.com/wet-boew/demos/theme-base/cont-secnav1-eng.html secondary navigation version 1] or [http://wet-boew.github.com/wet-boew/demos/theme-base/cont-secnav2-eng.html secondary navigation version 2]
# Correct the site title
# Correct the search field
# Correct the breadcrumb links or remove the breadcrumb
# Correct the site footer links
# Correct the '''Date modified/Date de modification'''

==Exemples==
* [http://wet-boew.github.com/wet-boew/demos/theme-base/index-eng.html Exemples pratiques en anglais]
* [http://wet-boew.github.com/wet-boew/demos/theme-base/index-fra.html Exemples pratiques en français]

==Développement==
Le code pour le thème base se trouve dans plusieurs places dans le dossier source de la BOEW&#160;: 
* [[theme-base/js/theme.js | https://github.com/wet-boew/wet-boew/blob/master/src/theme-base/js/theme.js]] - contient le JavaScript du thème base
* [[theme-base/sass/theme.scss | https://github.com/wet-boew/wet-boew/blob/master/src/theme-gcwu-intranet/sass/theme.scss]] - contient le CSS pour les pages de contenu du thème base
* [[theme-base/sass/theme-ie.scss | https://github.com/wet-boew/wet-boew/blob/master/src/theme-gcwu-intranet/sass/theme-ie.scss]] - contient le CSS spécifique à IE7/8 pour les pages des contenu du thème base
* [[theme-base/sass/includes/ | https://github.com/wet-boew/wet-boew/blob/master/src/theme-base/sass/includes/]] - contient les fichiers à inclure pour créer les fichies CSS du thème base
* [[theme-base/jquery.mobile/jquery.mobile.theme.css | https://github.com/wet-boew/wet-boew/blob/master/src/theme-base/jquery.mobile/jquery.mobile.theme.css]] - contient le CSS spécifique à jQuery Mobile du thème base
* [[theme-base/images/ | https://github.com/wet-boew/wet-boew/blob/master/src/theme-base/images/]] - contient les images du thème base
* [[theme-base/jquery.mobile/images/ | https://github.com/wet-boew/wet-boew/blob/master/src/theme-base/jquery.mobile/images/]] - contient les images spécifique à jQuery Mobile pour le thème base

==Problèmes connus==
* Les styles des CSS ne seront pas entièrement uniformes d’un fureteur à l’autre puisque plusieurs interpréteront différemment la syntaxe des CSS. 
* L'essai de facilité d'emploi est nécessaire pour les [http://wet-boew.github.com/wet-boew/demos/grids/grid-base-eng.html styles dans la système styles in the CSS grid system].

==Historique des versions==
* [https://github.com/wet-boew/wet-boew/commits/master/src/theme-base/js/theme.js Theme.js] 
* [https://github.com/wet-boew/wet-boew/commits/master/src/theme-base/sass/theme.scss Theme.scss] 
* [https://github.com/wet-boew/wet-boew/commits/master/src/theme-base/sass/theme-ie.scss Theme-ie.scss] 
* [https://github.com/wet-boew/wet-boew/commits/master/src/theme-base/jquery.mobile/jquery.mobile.theme.css Jquery.mobile.theme.css] 

===Related Documentation===
* [[ Barre de menu]]
* [[ Mega-menu | Mega menu ]]
* [[ Vertical-menu | Vertical menu ]]