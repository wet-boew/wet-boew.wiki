'''Needs translation and syncing with English text'''
* Les demandes de retrait sont les bienvenues. Assurez-vous d'apporter les changements dans la dernière version du code et de limiter le champ de validation (commit range) seulement aux fichiers que vous aviez l’intention de modifier (pour éviter les conflits).
* Les nouvelles composantes devraient être ajoutées dans un branchement de type feature-* (p. ex., feature-lightbox). 
** Les licences de toutes les nouvelles composantes et du code afférent doivent être compatibles avec la licence MIT utilisée par la Boîte à outils de l’expérience Web (BOEW).
** Les nouveaux modules d’extension devraient se servir de [https://raw.github.com/wiki/wet-boew/wet-boew/pluginTemplate.js pluginTemplate.js] comme base pour le code JavaScript.
** Inclure le bloc de texte sur les conditions d’utilisation de la BOEW dans tous les fichiers sources textuels soumis aux droits d’auteur de la Couronne.
* [http://validator.w3.org/nu/ Valider votre balisage HTML]. Le balisage devrait être en HTML5 bien formé. 
** Pour vérifier si le balisage est bien formé, valider à l’aide d’un préréglage XHTML5 et cocher la case «&#160;Be lax about HTTP Content-Type&#160;». 
* [http://jigsaw.w3.org/css-validator/validator.html.fr#validate_by_uri+with_options Valider votre CSS] en apportant les changements suivants aux paramètres par défaut&#160;:
** '''Profil&#160;:''' CSS niveau 3
** '''Extensions Propriétaires&#160;:''' Avertissements
* [http://www.jshint.com Valider votre code JavaScript] en apportant le changement suivant aux paramètres par défaut&#160;:
** '''Warn - When code is not in strict mode:''' false
* [[Optimiser votre code JavaScript, CSS et HTML]]
* Recommandations quant au formatage&#160;:
** Ajouter les tabulations en utilisant le [http://fr.wikipedia.org/wiki/Style_d%27indentation#Style_K.26R style d'indentation K&amp;R]
** Utiliser les guillemets simples pour les chaînes de caractères en JavaScript (de façon à ce que les guillemets doubles non échappés (unescaped) puissent être utilisés pour les attributs dans les données de sortie HTML)
* Fureteurs pris en charge (cet élément devrait faire l’objet d’une vérification)&#160;:
** [http://yuilibrary.com/yui/docs/tutorials/gbs/ Browser test baseline - YUI Graded Browser Support] (sauf Internet Explorer 6)