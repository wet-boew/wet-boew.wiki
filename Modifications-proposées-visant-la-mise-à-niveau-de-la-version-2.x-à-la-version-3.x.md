* Optimiser en temps réel la navigation dans le contenu des pages Web en fonction de la définition d’écran et des capacités de l’appareil utilisé (approche favorisant les applications mobiles).
* Dans la mesure du possible, exploiter en premier les caractéristiques propres au langage HTML5 (et prévoir des correctifs (polyfills) pour prendre en charge les navigateurs partiellement compatibles avec HTML5).
* Compiler les fonctions du langage et en minimiser la taille dans le support de balisage principal (ces fonctions ne seront plus disponibles sous la forme de fichiers JS et CSS distincts).
* Encoder les images en format 64 bits dans les fichiers CSS (avec des solutions de rechange (fallbacks) pour les navigateurs Internet Explorer, versions 7 et 8).
* Remplacer l’approche d’appel des fonctions fondé sur les paramètres par une approche fondée sur les classes.
* Déplacer les objets PE (Portable Executable), du début à la fin du corps.
* Ajouter un dictionnaire normalisé de toutes les fonctions BOEW (pour assurer l’uniformité des étiquettes et des messages).
* Ajouter la prise en charge de la localisation i18n pour faciliter l’affichage d’autres langues que le français et l’anglais.

h2. Amélioration de l’affichage

|_.Projet|_.Modifications proposées|_.Réduction de la maintenance (estimation)|_.Date cible|_.État|
|/2.Modèle de page Web archivée|Passer à une solution uniquement CSS pour la barre rouge supérieure (top red bar) (c.-à-d. position : fixe).|/2.9 0%|/2.May 24, 2012|/2.À l’essai. Modification proposée pour une solution uniquement CSS es ten cours de révision.|
|FAIT :* Formulation (wording) et approche à mettre à jour en fonction du résultat des essais du GTEU.|
|Charts and graphs support|Use the new table parser|10%|WET v3.0|Development in progress for the new table parser|
|/2.Custom typography|Returning to active status|/2.TBD|/2.WET v3.1|/2.|
|Will use WebFonts|
|/2.CSS Grid System|*DONE:* Move entirely to media queries (no JS)|/2.20%|/2.April 30, 2012|/2.In testing|
|*DONE:* Include mobile viewports|
|/2.Lightbox effect|*DONE:* Returning to active status|/2.n/a|/2.WET v3.0|/2.|
|Will use FancyBox|
|/2.Mathematical/scientific formula display|*DONE:* Returning to active status|/2.95%|/2.WET v3.0|/2.Performance issues need to be addressed.|
|*DONE:* Will use MathJax, relying on MathJax CDN|
|Progress bar|Use HTML5 progress element with a 3rd party progress bar polyfill|80%|WET v3.0||
|/3.Text highlighting|*DONE:* Cutting out search form and merging highlighting based on query string into the core|/3.75%|/3.May 24, 2012|/3.In testing|
|*DONE:* Adding HTML5 mark element on all highlighted words|
|Investigate how to navigate between highlighted words|
|Tracked changes|Merge with search term highlighting (continues to use ins and del elements, and leverages navigation feature)|100%|WET v3.0||
|Zebra striping|Adding table column highlighting|0%|May 11, 2012|In testing. Table column highlighting not implemented yet.|

h2. Form interface features

|_.Projet|_.Modifications proposées|_.Réduction de la maintenance (estimation)|_.Date cible|_.État|
|/2.Auto-complete for text input fields|Will use HTML5 input list + datalist with an autocomplete polyfill|/2.90%|/2.WET v3.0|/2.|
|Will investigate dynamic lookups|
|/2.Checkbox list enhancement|Being merged into the core and CSS Grid System|/2.100%|/2.WET v3.0|/2.|
|Project will be sunset|
|/2.Deselectable radio buttons|Being merged into the core (need to investigate appropriate HTML5 attributes)|/2.100%|/2.WET v3.0|/2.|
|Project will be sunset|
|Form enhancement|PPDF (Progresive Form Field Disclosure) first release|TBD|WET v3.0|On hold|
|Form validation|*DONE:* Add mobile support|10%|June 25, 2012|In testing|
|Slider control|Will use HTML5 input type=”range” with slider polyfill|80%|WET v3.0||

h2. Information sharing

|_.Projet|_.Modifications proposées|_.Réduction de la maintenance (estimation)|_.Date cible|_.État|
|Feedback form |*DONE:* Add mobile support|n/a|June 25, 2012|In testing|
|Rate this page project|Likely to return to active status|n/a|WET v3.0||
|Share widget |*DONE:* Addressing outstanding issues|0%|June 4, 2012|In testing|
|Web feeds widget |*DONE:* Enhance with Twitter support and EC weather support|0%|May 11, 2012|In testing|

h2. Interface enhancement

|_.Projet|_.Modifications proposées|_.Réduction de la maintenance (estimation)|_.Date cible|_.État|
|Calendar interface - Date picker|Using HTML5 input type=”date/datetime/month/week/time/datetime-local” with a datepicker polyfill as well as providing a GUI calendar mechanism|TBD|WET v3.0||
|Calendar interface - Events calendar|No changes necessary|0%|WET v3.0||
|/2.Coda slider|Merging into Tabbed interface|/2.100%|/2.WET v3.0|/2.|
|Project will be discontinued|
|Dialog box enhancement|Use HTML5 dialog element with dialog polyfill|TBD|WET v3.0||
|Expandable/collapsible content|Will HTML5 details + summary with an expand/hide polyfill|80%|WET v3.0||
|Filterable content|No changes necessary|n/a|WET v3.1||
|/4.Geomap|Update to latest version of OpenLayers|/4.TBD|/4.WET v3.0|/4.|
|Reduce dependency on YUI|
|Need to push fixes to OpenLayers rather than maintaining in plugin|
|Deal with keyboard navigation (e.g., what about data points)|
|/2.Multimedia player|Will use HTM5 video + source + track + menu with Flash fallback|/2.70%|/2.WET v3.0|/2.|
|*DONE:* Removing Silverlight support|
|/2.Panorama|Merging into Tabbed interface|/2.100%|/2.WET v3.0|/2.|
|Project will be discontinued|
|Table enhancement|TBD|TBD|WET v3.0||

h2. Navigation enhancement

|_.Projet|_.Modifications proposées|_.Réduction de la maintenance (estimation)|_.Date cible|_.État|
|Accessible footnotes |Adding smart return links (returns to point of origin in multiple reference footnotes)|0%|WET v3.0||
|Floating toolbar|No changes necessary|0%|WET v3.0||
|/2.Menu bar|*DONE:* Adding mobile support.|/2.50%|/2.May 11, 2012|/2.In testing. HTML5 elements not implemented yet (may not be needed).|
|*DONE:* Support for Horizontal sub-menu dropped|
|Open new window/tab|Project will be discontinued|100%|WET v3.0||
|Slide out tab widget|No changes necessary|0%|WET v3.0||
|/2.Tabbed interface|*DONE:* Adding mobile support.|/2.0%|/2.May 11, 2012|/2.In testing. Coda slider and Panorama not merged in yet.|
|Merging in Coda slider and Panorama|

h2. Personalisation

|_.Projet|_.Modifications proposées|_.Réduction de la maintenance (estimation)|_.Date cible|_.État|
|/2.Customizable interface|Returning to active status|/2.40%|/2.WET v3.1|/2.|
|Will use HTML5 draggable and dropzone with drag and drop polyfill|
|Geo-targeting|Will use HTML5 Geolocation API with geolocation polyfill|80%|WET v3.0||
|/2.Style switcher|Merging into Customizable interface|/2.100%|/2.WET v3.1|/2.|
|Project will be discontinued|

h2. Utility

|_.Projet|_.Modifications proposées|_.Réduction de la maintenance (estimation)|_.Date cible|_.État|
|Language selector project|No changes necessary|0%|WET v3.0||
|Optimal content examples|Will add more examples|0%|WET v3.0||
|Optimal content development tools|Automated tool for complex table validity|n/a|WET v3.0|On hold until the release of the table parser|
|Session timeout|No changes necessary|0%|WET v3.0||

h2. Web management

|_.Projet|_.Modifications proposées|_.Réduction de la maintenance (estimation)|_.Date cible|_.État|
|Accessibility responsibility breakdown|0%|Updating with new content|WET v3.0||
|GC style guide|No changes necessary|0%|WET v3.0||
|Web accessibility assessment methodology|No changes necessary|0%|WET v3.0||

h2. WET themes

|_.Projet|_.Modifications proposées|_.Réduction de la maintenance (estimation)|_.Date cible|_.État|
|GC intranet theme|*DONE:* Adding mobile-specific layout and design|0%|June 26, 2012||
|GC Web Usability theme|*DONE:* Adding mobile-specific layout and design|0%|May 11, 2012|In testing|

h2. Framework variants

|_.Projet|_.Modifications proposées|_.Réduction de la maintenance (estimation)|_.Date cible|_.État|
|.NET variant|Adding mobile-specific layout and design|0%|WET v3.0||
|Drupal variant|*DONE:* Migrate to new framework.|0%|July 3, 2012||
|/2.Mobile device variant|*DONE:* Merging into the core (due to mobile-first approach)|/2.100%|/2.May 11, 2012|/2.In testing|
|*DONE:* Project will be discontinued|
|PHP variant|No changes necessary|0%|WET v3.0||
|SSI variant|No changes necessary|0%|WET v3.0||

h2. To be decided

* Accessibil-IT theme
* Accessible CAPTCHA
* Active link indicator
* ASP variant
* CLF 2.0 theme
* CodeIgniter variant
* Dot Net Nuke variant
* General theme
* Java variant
* Outlook Web application variant
* Ruby on Rails variant
* SharePoint variant
* TerraFirma2 theme
* Testing techniques repository
* Text/HTML edit widget project
* TYPO3 variant
* Web monitoring and management
* WET feature detection
* WordPress variant
* XML/XSLT Abstraction

h2. Discontinued

* Client-side CSS
* ColdFusion variant
* Comment on this page
* Cookie handling project (duplicates functionality in the core)
* Countdown
* ELGG variant
* Form button enhancement (duplicates WebForms2 functionality that is being added to the core)
* Helpful 404 error pages
* HTML form to printable output project 
* Image-free rounded corners (duplicates functionality in the core)
* Language of preferences cookies (more generic solution to be implemented in the core)
* Mediawiki variant
* Moodle variant
* Movable content project (duplicates Customizable interface)
* Multimedia conversion service
* Open new window/tab
* Perl variant
* Save page to alternate format
* Select field enhancement (duplicates WebForms2 functionality that is being added to the core)
* Semantic Web 
* Slideshow (duplicates Tabbed interface)
* Social media updates widget (duplicates Web feeds widget)
* Suggested pages
* TeamSite variant
* Text input field enhancement (duplicates WebForms2 functionality that is being added to the core)
* Uploaded widget (duplicates WebForms2 functionality that is being added to the core)
* Username and password interface (duplicates WebForms2 functionality that is being added to the core)
* Web form wizard
* WET manager
* YAF variant