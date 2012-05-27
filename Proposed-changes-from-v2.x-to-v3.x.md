* Dynamically optimizing navigation and content of Web pages based upon screen size and device capabilities (mobile-first approach)
* Leveraging native HTML5 features first wherever possible (with polyfill solutions to support browsers with insufficient HTML5 support)
* All features will be compiled and minified in the core (no longer available as separate JS and CSS files)
* Images will be Base64 encoded in the CSS files (with fallback for IE7-8)
* Replace params-based approach for calling features with a class-based approach
* PE object will be moved from the head to the end of the body
* Adding standardized dictionary for all WET features (to ensure consistent labels and messaging)
* Adding i18n localisation support to make it easy to support more than just English or French

h2. Display enhancement features

{direction:ltr}(open parent). |_.Project|_.Proposed changes|_.Reduction in maintenance (estimate)|_.Target date|
{direction:ltr}(odd). |/2.Archived Web Page template|Change to CSS-only solution for top red bar (e.g., position:fixed)|/2.90%|/2.WET v3.0|
{direction:ltr}(odd). |Wording and approach to be updated based upon UXWG testing|
{direction:ltr}(even). |Charts and graphs support|TBD|TBD|May 14, 2012|
{direction:ltr}(odd). |/2.Custom typography|Returning to active status|/2.TBD|/2.WET v3.1|
{direction:ltr}(odd). |Will use WebFonts|
{direction:ltr}(even). |/2.CSS Grid System|Move entirely to media queries (no JS)|/2.20%|/2.April 30, 2012|
{direction:ltr}(even). |Include mobile viewports|
{direction:ltr}(odd). |/2.Lightbox effect|Returning to active status|/2.n/a|/2.WET v3.0|
{direction:ltr}(odd). |Will use FancyBox|
{direction:ltr}(even). |/2.Mathematical/scientific formula display|Returning to active status|/2.95%|/2.April 30, 2012|
{direction:ltr}(even). |Will use MathJax, relying on MathJax CDN|
{direction:ltr}(odd). |Progress bar|Use HTML5 progress element with a 3rd party progress bar polyfill|80%|June 12, 2012|
{direction:ltr}(even). |/3.Search term highlighting|Cutting out search form and merging highlighting based on query string into the core|/3.75%|/3.June 12, 2012|
{direction:ltr}(even). |Adding HTML5 mark element on all highlighted words|
{direction:ltr}(even). |Investigate how to navigate between highlighted words|
{direction:ltr}(odd). |Tracked changes|Merge with search term highlighting (continues to use ins and del elements, and leverages navigation feature)|100%|June 12, 2012|
{direction:ltr}(even). |Zebra striping|Adding table column highlighting|0%|April 30, 2012|

h2. Form interface features

{direction:ltr}(open parent). |_.Project|_.Proposed changes|_.Reduction in maintenance (estimate)|_.Target date|
{direction:ltr}(odd). |/2.Auto-complete for text input fields|Will use HTML5 input list + datalist with an autocomplete polyfill|/2.90%|/2.WET v3.0|
{direction:ltr}(odd). |Will investigate dynamic lookups|
{direction:ltr}(even). |/2.Checkbox list enhancement|Being merged into the core and CSS Grid System|/2.100%|/2.WET v3.0|
{direction:ltr}(even). |Project will be sunset|
{direction:ltr}(odd). |/2.Deselectable radio buttons|Being merged into the core (need to investigate appropriate HTML5 attributes)|/2.100%|/2.WET v3.0|
{direction:ltr}(odd). |Project will be sunset|
{direction:ltr}(even). |Form enhancement|TBD|TBD|WET v3.0|
{direction:ltr}(odd). |Form validation|TBD|TBD|WET v3.0|
{direction:ltr}(even). |Slider control|Will use HTML5 input type=”range” with slider polyfill|80%|WET v3.0|

h2. Information sharing

{direction:ltr}(open parent). |_.Project|_.Proposed changes|_.Reduction in maintenance (estimate)|_.Target date|
{direction:ltr}(odd). |Feedback form |No changes necessary|n/a|WET v3.0|
{direction:ltr}(even). |Rate this page project|Likely to return to active status|n/a|WET v3.0|
{direction:ltr}(odd). |Share widget |Addressing outstanding issues|0%|May 14, 2012|
{direction:ltr}(even). |Web feeds widget |Enhance with Twitter support and EC weather support|0%|April 30, 2012|

h2. Interface enhancement

{direction:ltr}(open parent). |_.Project|_.Proposed changes|_.Reduction in maintenance (estimate)|_.Target date|
{direction:ltr}(odd). |Calendar interface - Date picker|Using HTML5 input type=”date/datetime/month/week/time/datetime-local” with a datepicker polyfill as well as providing a GUI calendar mechanism|TBD|WET v3.0|
{direction:ltr}(even). |Calendar interface - Events calendar|No changes necessary|0%|WET v3.0|
{direction:ltr}(odd). |/2.Coda slider|Merging into Tabbed interface|/2.100%|/2.WET v3.0|
{direction:ltr}(odd). |Project will be discontinued|
{direction:ltr}(even). |Dialog box enhancement|Use HTML5 dialog element with dialog polyfill|TBD|WET v3.0|
{direction:ltr}(odd). |Expandable/collapsible content|Will HTML5 details + summary with an expand/hide polyfill|80%|WET v3.0|
{direction:ltr}(even). |Filterable content|No changes necessary|n/a|WET v3.1|
{direction:ltr}(odd). |/4.Geomap|Update to latest version of OpenLayers|/4.TBD|/4.WET v3.0|
{direction:ltr}(odd). |Reduce dependency on YUI|
{direction:ltr}(odd). |Need to push fixes to OpenLayers rather than maintaining in plugin|
{direction:ltr}(odd). |Deal with keyboard navigation (e.g., what about data points)|
{direction:ltr}(even). |/2.Multimedia player|Will use HTM5 video + source + track + menu with Flash fallback|/2.70%|/2.WET v3.0|
{direction:ltr}(even). |Removing Silverlight support|
{direction:ltr}(odd). |/2.Panorama|Merging into Tabbed interface|/2.100%|/2.WET v3.0|
{direction:ltr}(odd). |Project will be discontinued|
{direction:ltr}(even). |Table enhancement|TBD|TBD|WET v3.0|

h2. Navigation enhancement

{direction:ltr}(open parent). |_.Project|_.Proposed changes|_.Reduction in maintenance (estimate)|_.Target date|
{direction:ltr}(odd). |Accessible footnotes |Adding smart return links (returns to point of origin in multiple reference footnotes)|0%|WET v3.0|
{direction:ltr}(even). |Floating toolbar|No changes necessary|0%|WET v3.0|
{direction:ltr}(odd). |/2.Menu bar|Will use HTML5 menu + command + hr/li/label/select/optgroup/option/select with menu polyfill|/2.50%|/2.WET v3.0|
{direction:ltr}(odd). |Support for Horizontal sub-menu dropped|
{direction:ltr}(even). |Open new window/tab|No changes necessary|0%|WET v3.0|
{direction:ltr}(odd). |Slide out tab widget|No changes necessary|0%|WET v3.0|
{direction:ltr}(even). |Tabbed interface|Merging in Coda slider and Panorama|0%|April 30, 2012|

h2. Personalisation

{direction:ltr}(open parent). |_.Project|_.Proposed changes|_.Reduction in maintenance (estimate)|_.Target date|
{direction:ltr}(odd). |/2.Customizable interface|Returning to active status|/2.40%|/2.WET v3.1|
{direction:ltr}(odd). |Will use HTML5 draggable and dropzone with drag and drop polyfill|
{direction:ltr}(even). |Geo-targeting|Will use HTML5 Geolocation API with geolocation polyfill|80%|WET v3.0|
{direction:ltr}(odd). |Helpful 404 error pages|Project will be discontinued|100%|n/a|
{direction:ltr}(even). |/2.Style switcher|Merging into Customizable interface|/2.100%|/2.WET v3.1|
{direction:ltr}(even). |Project will be discontinued|

h2. Utility

{direction:ltr}(open parent). |_.Project|_.Proposed changes|_.Reduction in maintenance (estimate)|_.Target date|
{direction:ltr}(odd). |Language selector project|No changes necessary|0%|WET v3.0|
{direction:ltr}(even). |Optimal content examples|Will add more examples|0%|WET v3.0|
{direction:ltr}(even). |Optimal content development tools|No changes necessary|n/a|WET v3.0|
{direction:ltr}(odd). |Session timeout|No changes necessary|0%|WET v3.0|

h2. Web management

{direction:ltr}(open parent). |_.Project|_.Proposed changes|_.Reduction in maintenance (estimate)|_.Target date|
{direction:ltr}(odd). |Accessibility responsibility breakdown|TBD|TBD|WET v3.0|
{direction:ltr}(even). |GC style guide|No changes necessary|0%|WET v3.0|
{direction:ltr}(odd). |Web accessibility assessment methodology|No changes necessary|0%|WET v3.0|

h2. WET themes

{direction:ltr}(open parent). |_.Project|_.Proposed changes|_.Reduction in maintenance (estimate)|_.Target date|
{direction:ltr}(odd). |GC intranet theme|Adding mobile-specific layout and design|0%|WET v3.0|
{direction:ltr}(even). |GC Web Usability theme|Adding mobile-specific layout and design|0%|April 30, 2012|

h2. Framework variants

{direction:ltr}(open parent). |_.Project|_.Proposed changes|_.Reduction in maintenance (estimate)|_.Target date|
{direction:ltr}(odd). |.NET variant|Adding mobile-specific layout and design|0%|WET v3.0|
{direction:ltr}(even). |Drupal variant|No changes necessary|0%|WET v3.0|
{direction:ltr}(odd). |/2.Mobile device variant|Merging into the core (due to mobile-first approach)|/2.100%|/2.April 30, 2012|
{direction:ltr}(odd). |Project will be discontinued|
{direction:ltr}(even). |PHP variant|No changes necessary|0%|WET v3.0|
{direction:ltr}(odd). |SSI variant|No changes necessary|0%|WET v3.0|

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
* HTML form to printable output project 
* Image-free rounded corners (duplicates functionality in the core)
* Language of preferences cookies (more generic solution to be implemented in the core)
* Mediawiki variant
* Moodle variant
* Movable content project (duplicates Customizable interface)
* Multimedia conversion service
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