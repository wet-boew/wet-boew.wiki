<p align="right">''[[Session storage (sessionStorage polyfill, Web Storage (HTML5)) | english]]''</p>

==Vue d'ensemble==
'''Chef du project :''' Paul Jackson ([[@pjackson28| https://github.com/pjackson28]])

===Description===
L'objet HTML5 sessionStorage est utilisé pour maintenir les données d'une session. Ce composant ajoute le soutien pour ces éléments dans les navigateurs qui n'ont pas déjà la prise en charge native.

===Avantages===
* Le correctif est lancé automatiquement dans les navigateurs ne supportant pas l'objet '''sessionStorage'''. 

===Recommended usage===
Maintenir les données d'une session.

===Code d'exemple===
<pre>
valeur = sessionStorage.getItem('variable');
sessionStorage.setItem('variable', valeur);
</pre>

==Exemples==
* [http://wet-boew.github.com/wet-boew/demos/webstorage/sessionstorage-eng.html Exemple en anglais]
* [http://wet-boew.github.com/wet-boew/demos/webstorage/sessionstorage-fra.html Exemple en français]

==Développement==
Le correctif pour '''sessionStorage''' est dépendent sur le soutien natif pour l'objet '''sessionStorage''' et le correctif pour '''sessionStorage'''.

Le code pour le correctif pour '''sessionStorage''' se trouve dans la répertoire '''source''' de la BOEW&#160;:
* [[js/polyfills/sessionstorage.js | https://github.com/wet-boew/wet-boew/blob/master/src/js/polyfills/sessionstorage.js]] - contient le code JavaScript pour le correctif pour '''sessionStorage'''

==Problèmes connus==
Ce correctif dépend sur les témoins alors ne fonction pas où les témoins ne peuvent pas être utilisés (p. ex., visiter la page hors connexion).

==Historique des versions==
* [https://github.com/wet-boew/wet-boew/commits/master/src/js/polyfills/sessionstorage.js Sessionstorage.js] 

==Références==
* [http://www.w3.org/TR/webstorage/#the-sessionstorage-attribute HTML5 Web Storage sessionStorage attribute]