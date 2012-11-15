<p align="right">''[[Compteur (correctif pour meter) | français]]''</p>
==Overview==
'''Project lead:''' Paul Jackson ([[@pjackson28| https://github.com/pjackson28]])

===Purpose===
The HTML5 '''meter'''elements displays a scalar measurement in a know range. Because some browsers do not support this functionality natively, this polyfill emulates the same functionality using generic HTML and WAI-ARIA.

===Rationale===
Browsers that do not support the '''meter''' element natively ignore the meter functionality and therefore, nothing would be displayed. This polyfill ensures that the meter is displayed and the necessary information is exposed to assistive technologies by adding ARIA.

==Implementation==
To use the polyfill, the standard '''meter''' element must be used. In cases where browser don't support this element, the polyfill is automatically loaded.

===Parameters/Options===
The meter polyfill accepts the same six parameters as the HTML5 '''meter''' element. 

===Example Code===
[[Working examples | http://wet-boew.github.com/wet-boew/demos/meter/meter-eng.html]]

====Normal====
<pre>
<meter min="20" value="65" max="80">75% (normal)</meter>
</pre>

====Too high====
<pre>
<meter min="0" value="90" max="100" high="80">90% (too high)</meter>
</pre>

====Too low====
<pre>
<meter min="100" low="120" value="115" max="200" high="180">15% (too low)</meter>
</pre>

==Examples==
* [http://wet-boew.github.com/wet-boew/demos/details/details-eng.html English examples]
* [http://wet-boew.github.com/wet-boew/demos/details/details-fra.html French examples]

==Development==
Meter is dependent upon native support for the HTML5 '''meter''' element or the meter polyfill.

The code for the meter polyfill is located in several places within the '''source''' folder of WET:
* [[js/polyfills/meter.js | https://github.com/wet-boew/wet-boew/blob/master/src/js/polyfills/meter.js]] - contains the JavaScript code for the meter polyfill
* [[js/sass/includes/_meter.scss | https://github.com/wet-boew/wet-boew/blob/master/src/js/sass/includes/_meter.scss]] - contains the CSS for the meter polyfill

==Known Issues==
There are no known issues at this point in time. 

==Version History==
* [https://github.com/wet-boew/wet-boew/commits/master/src/js/polyfills/meter.js Meter.js] 
* [https://github.com/wet-boew/wet-boew/commits/master/src/js/sass/includes/_meter.scss _meter.scss]

==References==
* [http://www.w3.org/TR/html5/interactive-elements.html#the-meter-element HTML5 meter element]