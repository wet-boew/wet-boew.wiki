## DRAFT

### Events
wb-ready.wb (v4.0.5+) 	

Triggered automatically when WET has finished loading and executing. 	Used to identify when all WET plugins and polyfills have finished loading and executing.

**Using JQuery to bind an event to wb-ready.wb**
````js
$( document ).on( "wb-ready.wb", function( event ) {
  //Code goes here
});
````

**Using Vanilla JS to bind an event to wb-ready.wb**
*Note: this will only work if your browser supports addEventListener More at [MDN addEventListener](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget.addEventListener)
````js
document.addEventListener("wb-ready.wb", function( event ) { 
  //Code goes here
});
````