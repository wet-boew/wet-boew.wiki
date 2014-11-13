## DRAFT

### Events
wb-ready.wb (v4.0.5+) 	

Triggered automatically when WET has finished loading and executing. 	Used to identify when all WET plugins and polyfills have finished loading and executing.

````js
$( document ).on( "wb-ready.wb", function( event ) {
});