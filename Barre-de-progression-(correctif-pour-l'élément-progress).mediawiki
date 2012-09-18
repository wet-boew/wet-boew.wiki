<p align="right">''[[Progress bar (progress polyfill) | english]]''</p>

==Background==
'''Chef du project :''' Laurent Goderre([[@LaurentGoderre| https://github.com/LaurentGoderre]])

===Purpose===
The HTML5 <code>progress</code> element allows to display the progress of a task. Because some browsers do not support this functionality natively, this polyfill emulates the same functionality using generic HTML and WAI-ARIA.

===Rationale===
Browsers that do not support the <code>progress</code> element natively ignore the progress bar and therefore, nothing is displayed and its content is not exposed to assistive technologies. This polyfill ensures that the progress is visually conveyed through a progress bar and exposed to assistive technologies by adding ARIA.

==Implementation==
To use the polyfill, a standard progress element must be used. In cases where browser don't support the progress element, the polyfill is automatically loaded.

===Parameters/Options===
The progress bar polyfill accepts two parameters: <code>max</code> and <code>value</code>. Neither of these parameters are required. 

====Value Parameter====
This parameter represent the progress of the task and can be any decimal number between 0 and the <code>max</code> value. If <code>value</code> is omitted, the progress bar is considered to be undeterminate, which means that there is no indication on the actual progress of the task.

====Max Parameter====
This parameter represent the maximum progress for the task. When the value parameter is set to the maximum value, the task is considered complete. The <code>max</code> parameter can be any positive decimal number. If the parameter is omitted, the default value of 1.0 is assumed.

===Example Code===
The working examples are located [[here | http://wet-boew.github.com/wet-boew/demos/progress/progress-eng.html]]

====Task in Progress====
<pre>
<progress value="25" max="100" />
</pre>

====Completed Task====
<pre>
<progress value="50" max="50" />
</pre>

====Task of Unknown Progress====
<pre>
<progress />
</pre>

or

<pre>
<progress max="50" />
</pre>

==Exemples==
* [http://wet-boew.github.com/wet-boew/demos/progress/progress-eng.html Exemples en anglais]
* [http://wet-boew.github.com/wet-boew/demos/progress/progress-fra.html Exemples en français]

==Développement==
La barre de progression es dépendent sur le soutien natif pour l'élément '''progress''' de html et le correctif pour l'élément '''progress'''.

Le code pour la barre de progression se trouve à plusieurs endroits dans la répertoire '''source''' de la BOEW&#160;:
* [[js/polyfills/progress.js | https://github.com/wet-boew/wet-boew/blob/master/src/js/polyfills/progress.js]] - contient le code JavaScript pour le correctif pour l'élément '''progress'''
* [[js/sass/progress.scss | https://github.com/wet-boew/wet-boew/blob/master/src/js/sass/progress.scss]] - contient le CSS pour le correctif pour l'élément '''progress'''
* [[js/images/progress/ | https://github.com/wet-boew/wet-boew/blob/master/src/js/images/progress/]] - contient les images pour le correctif pour l'élément '''progress'''

==Problèmes connus==
Il n’existe actuellement aucun problème connu. 

==Historique des versions==
* [https://github.com/wet-boew/wet-boew/commits/master/src/js/polyfills/progress.js Progress.js] 
* [https://github.com/wet-boew/wet-boew/commits/master/src/js/sass/progress.scss Progress.scss]

==Références==
* [http://www.w3.org/TR/html5/the-progress-element.html#the-progress-element &Eacute;lément progrss - HTML5]