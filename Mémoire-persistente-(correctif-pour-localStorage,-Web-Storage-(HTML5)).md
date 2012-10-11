<p align="right">''[[Persistent storage (localStorage polyfill, Web Storage (HTML5)) | english]]''</p>

==Vue d'ensemble==
'''Chef du project :''' Paul Jackson ([[@pjackson28| https://github.com/pjackson28]])

===Description===
L'objet HTML5 localStorage est utilisé pour maintenir les données avec persistance (sans date d'expiration). Ce composant ajoute le soutien pour ces éléments dans les navigateurs qui n'ont pas déjà la prise en charge native.

===Avantages===
* In cases where browser don't support '''localStorage''', the polyfill is automatically loaded.
* Le correctif est lancé automatiquement dans les navigateurs ne supportant pas l'objet '''localStorage'''. 

===Recommended usage===
Maintenir les données avec persistance (sans date d'expiration).

===Code d'exemple===
<pre>
valeur = localStorage.getItem('variable');
localStorage.setItem('variable', valeur);
</pre>

==Exemples==
* [http://wet-boew.github.com/wet-boew/demos/webstorage/localstorage-eng.html Exemple en anglais]
* [http://wet-boew.github.com/wet-boew/demos/webstorage/localstorage-fra.html Exemple en français]

==Développement==
Le correctif pour '''localStorage''' est dépendent sur le soutien natif pour l'objet '''localStorage''' et le correctif pour '''localStorage'''.

Le code pour le correctif pour '''localStorage''' se trouve dans la répertoire '''source''' de la BOEW&#160;:
* [[js/polyfills/localstorage.js | https://github.com/wet-boew/wet-boew/blob/master/src/js/polyfills/localstorage.js]] - contient le code JavaScript pour le correctif pour '''localStorage'''

==Problèmes connus==
Il n’existe actuellement aucun problème connu. 

==Historique des versions==
* [https://github.com/wet-boew/wet-boew/commits/master/src/js/polyfills/progress.js Localstorage.js] 

==Références==
* [http://www.w3.org/TR/webstorage/#the-localstorage-attribute HTML5 Web Storage localStorage attribute]