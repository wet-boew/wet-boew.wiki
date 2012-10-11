<p align="right">''[[Mémoire persistente (correctif pour localStorage, Web Storage (HTML5)) | français]]''</p>

==Overview==
'''Project lead:''' Paul Jackson ([[@pjackson28 | https://github.com/pjackson28]])

===Description===
The HTML5 Web Storage '''localStorage''' object is used to store data persistently (no expiration date). Because some browsers do not support this functionality natively, this polyfill emulates the same functionality.

===Benefits===
* In cases where browser don't support '''localStorage''', the polyfill is automatically loaded.

===Recommended usage===
Storing data persistently (no expiration date).

===Example Code===
<pre>
value = localStorage.getItem('variable');
localStorage.setItem('variable', value);
</pre>

==Examples==
* [http://wet-boew.github.com/wet-boew/demos/webstorage/localstorage-eng.html English example]
* [http://wet-boew.github.com/wet-boew/demos/webstorage/localstorage-fra.html French example]

==Development==
Persistent storage functionality is dependent upon native support for the HTML5 Web Storage '''localStorage''' object or the '''localStorage''' polyfill.

The code for the '''localStorage''' polyfill is located within the '''source''' folder of WET:
* [[js/polyfills/localstorage.js | https://github.com/wet-boew/wet-boew/blob/master/src/js/polyfills/localstorage.js]] - contains the JavaScript code for the '''localStorage''' polyfill

==Known Issues==
There are no known issues at this point in time. 

==Version History==
* [https://github.com/wet-boew/wet-boew/commits/master/src/js/polyfills/localstorage.js Localstorage.js] 

==References==
* [http://www.w3.org/TR/webstorage/#the-sessionstorage-attribute HTML5 Web Storage attribute]