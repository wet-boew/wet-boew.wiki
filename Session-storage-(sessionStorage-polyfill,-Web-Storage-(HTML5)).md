<p align="right">''[[Mémoire de session (correctif pour sessionStorage, Web Storage (HTML5)) | français]]''</p>

==Overview==
'''Project lead:''' Paul Jackson ([[@pjackson28 | https://github.com/pjackson28]])

===Description===
The HTML5 Web Storage '''sessionStorage''' object is used to store data for the current session. Because some browsers do not support this functionality natively, this polyfill emulates the same functionality.

===Benefits===
* In cases where browser don't support '''sessionStorage''', the polyfill is automatically loaded.

===Recommended usage===
Storing data for the current session.

===Example Code===
<pre>
value = sessionStorage.getItem('variable');
sessionStorage.setItem('variable', value);
</pre>

==Examples==
* [http://wet-boew.github.com/wet-boew/demos/webstorage/sessionstorage-eng.html English example]
* [http://wet-boew.github.com/wet-boew/demos/webstorage/sessionstorage-fra.html French example]

==Development==
Session storage functionality is dependent upon native support for the HTML5 Web Storage '''sessionStorage''' object or the '''sessionStorage''' polyfill.

The code for the '''sessionStorage''' polyfill is located within the '''source''' folder of WET:
* [[js/polyfills/sessionstorage.js | https://github.com/wet-boew/wet-boew/blob/master/src/js/polyfills/sessionstorage.js]] - contains the JavaScript code for the '''sessionStorage''' polyfill

==Known Issues==
This polyfill is dependent upon cookies so will not work where cookies can't be used (e.g., viewing the page offline).

==Version History==
* [https://github.com/wet-boew/wet-boew/commits/master/src/js/polyfills/sessionstorage.js Sessionstorage.js] 

==References==
* [http://www.w3.org/TR/webstorage/#the-sessionstorage-attribute HTML5 Web Storage attribute]