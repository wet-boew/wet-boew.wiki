## Introduction

This is an implementation guide for [W3C's "semantic web"](http://www.w3.org/standards/semanticweb/) attribute level extensions for the Government of Canada's Web Interoperability standard.  This guide includes descriptions of [core types](#l3-CoreTypes), their key properties, type examples, general [property standards](#l2-PropertyStd) and [full page samples](#l2-FullPageSamp).

This document is written for implementers with an understanding of the [Lite Resource Description Framework (RDFa Lite)](http://www.w3.org/TR/rdfa-lite/) and the [schema.org vocabulary](http://www.schema.org).  Use examples directly from below. If you need a variation, modification, extension or less detail for your context, you should understand the proper syntax. You will also be required to follow all [base design choices](#l2-StrictKeyDef).

## <a id="l2-StrictKeyDef"></a>Base design choices

Interoperability and resilient exposed data relies on a consistent implementation of the structure and the data used for key elements.

### Explicit type definitions

Implicit definitions of elements, and the assumptions therein, can lead to unexpected consequences.  Consistent results from implicit definitions require an in-depth understanding of the technology (rather?) than requiring explicit tags.

To make application easy and to encourage consistent results schema.org objects should be defined, as recommended, explicitly with use of the "typeof" attribute and proper nesting.

### <a id="l3-StrictKeyDef"></a>Strict key definitions

Key properties are the links between objects, the interoperability of exposed data relies on the existence and data consistency in those key fields.  Authoritative sources and/or standards will be required for key fields to ensure consistency and maximize reliable linkages.

## Implementation

### <a id="l3-CoreTypes"></a>Core types

#### <a id="type-WebPage"></a>WebPage [[schema.org](http://schema.org/WebPage)]

The WebPage type is intended to expose HTML delivery platform properties. Exposed properties are fixed and uniquely identify the page, page contents and last modification to that page. Primary site navigation is also identified with the expectation top tasks will be defined in WET version 4.

##### Sole properties and additional navigational element

* breadcrumb
* mainContentOfPage
* dateModified
* SiteNavigationElement

##### Template
```html
	<html>
		<body vocab="http://schema.org/" typeof="WebPage">
			
			<span property="breadcrumb">
				breadcrumb
				<!-- breadcrumb elements -->
			</span>

			<span property="mainContentOfPage">
				mainContentOfPage
				<!-- main content -->
			</span>

			<span typeof="SiteNavigationElement">
				Navigation 
				<!-- navigational elements -->
			</span>

		</body>
	</html>
```
#### <a id="type-PostalAddress"></a>PostalAddress [[schema.org](http://schema.org/PostalAddress)]

Description of a postal address

##### Key properties

For street address:

* [streetAddress](#std-CPAG)
* [addressLocality](#std-CPAG)
* [addressRegion](#std-CPAG)
* [addressCountry](#std-CPIDL)

OR 

For post office box:

* [postOfficeBoxNumber](#std-CPAG)
* [addressLocality](#std-CPAG)
* [addressRegion](#std-CPAG)
* [addressCountry](#std-CPIDL)

##### Examples

Street address:
```html
	<span vocab="http://schema.org" typeof="PostalAddress">
		<span property="streetAddress">240, Sparks Street</span>,
		<span property="addressLocality">Ottawa</span>, 
		<span property="addressRegion">ON</span>,
		<span property="addressCountry">CANADA</span>
		<span property="postalCode">K1A 0G6</span>
	</span>
```
Rural route:
```html
	<span vocab="http://schema.org" typeof="PostalAddress">
		<span property="streetAddress">RR 6 STN Main</span>,
		<span property="addressLocality">Millarville</span>, 
		<span property="addressRegion">AB</span>,
		<span property="addressCountry">CANADA</span>
		<span property="postalCode">T0L 1K0</span>
	</span>
```
Post office box:
```html
	<span vocab="http://schema.org" typeof="PostalAddress">
		<span property="postOfficeBoxNumber">PO BOX 4001 STN A</span>,
		<span property="addressLocality">Ottawa</span>, 
		<span property="addressRegion">ON</span>, 
		<span property="addressCountry">CANADA</span>
		<span property="postalCode">V8X 3X4</span>
	</span>
```
#### <a id="type-Person"></a>Person [[schema.org](http://schema.org/Person)]

Description of an individual extendable for biographies, relationships and additional properties as described by schema.org.

##### Key properties

* [email](#std-AuthEmail)

##### Examples

Minimum contact:
```html
	<p vocab="http://schema.org" typeof="Person">
	    <span property="email"><a href="mailto:John.Doe@parl.gc.ca">John.Doe@parl.gc.ca</a></span>		
	</p>
```
General contact sheet:
```html
	<p vocab="http://schema.org" typeof="Person">
		<span property="givenName">John</span> <span property="additional">D</span> <span property="familyName">Doe</span>
		<span property="jobTitle">Manager</span>
	 
		<span property="location" typeof="Place">
			<span property="address" typeof="PostalAddress">
				<span property="streetAddress">240, Sparks Street</span>,
				<span property="addressLocality">Ottawa</span>, 
				<span property="addressRegion">ON</span>,
				<span property="addressRegion">CANADA</span>
				<span property="postalCode">K1A 0G6</span>
			</span>
		</span>

		<span property="telephone">(888) 123-4567</span><br>
		<span property="email"><a href="mailto:John.Doe@parl.gc.ca">John.Doe@parl.gc.ca</a></span>		
	</p>
```

#### <a id="type-Organization"></a>Organization [[schema.org](http://schema.org/Organization)]

Description of an organization, may be extended to create an architecture.

##### Key properties

* [legalName](#std-AuthLegalName)

##### Examples

Minimum description:
```html
	<p vocab="http://schema.org" typeof="Organization">
		<span property="legalName">Parliament of Canada - Parlement du Canada</span>
	</p>
```
Base example:
```html
	<p vocab="http://schema.org" typeof="Organization">
		<span property="legalName">Parliament of Canada - Parlement du Canada</span>
	 
		<span property="location" typeof="Place">
			<span property="address" typeof="PostalAddress">
				<span property="streetAddress">Parliament of Canada</span>,
				<span property="addressLocality">Ottawa</span>, 
				<span property="addressRegion">ON</span>,
				<span property="addressRegion">CANADA</span>
				<span property="postalCode">K1A 0A9</span>
			</span><br>

			Toll-free ( Canada ): <span property="telephone">(866) 599-4999</span><br>
			Telephone :  <span property="telephone">(613) 992-4793</span><br>
			TTY: <span property="telephone">(613) 995-2266</span><br>
			<span property="email"><a href="mailto:info@parl.gc.ca">info@parl.gc.ca</a></span>		
		</span>

	</p>
```
#### <a id="type-Place"></a>Place [[schema.org](http://schema.org/Place)]

Description of a place, extendable from an office to a conference center with multiple events.

##### Key properties

* address -> [PostalAddress](#type-PostalAddress)

##### Examples

Base example:
```html
	<span vocab="http://schema.org" typeof="Place">
		<span property="address" typeof="PostalAddress">
			<span property="streetAddress">Parliament of Canada</span>,
			<span property="addressLocality">Ottawa</span>, 
			<span property="addressRegion">ON</span>,
			<span property="addressRegion">CANADA</span>
			<span property="postalCode">K1A 0A9</span>
		</span><br>

		Toll-free ( Canada ): <span property="telephone">(866) 599-4999</span><br>
		Telephone :  <span property="telephone">(613) 992-4793</span><br>
		TTY: <span property="telephone">(613) 995-2266</span><br>
		<span property="email"><a href="mailto:info@parl.gc.ca">info@parl.gc.ca</a></span>		
	</span>
```
#### <a id="type-Place"></a>Event [[schema.org](http://schema.org/Event)]

Description of an event extendable to meetings with attendees to large scale events with performers. 

##### Key properties

* [startDate](#std-ISO8601)
* Location -> [Place](#type-Place) or [PostalAddress](#type-PostalAddress)

##### Examples

Base example:
```html
	<span vocab="http://schema.org" typeof="Event">
	    Location: 
	    <span property="location" typeof="Place">
	        <span property="description">Corner Brook, Newfoundland & Labrador City Hall</span><br>
	        <span property="address" typeof="PostalAddress">
	            <span property="streetAddress">5, Park Street</span>,<br>
	            <span property="addressLocality">Corner Brook</span>,<br>
	            <span property="addressRegion">Newfoundland and Labrador</span><br>
	        </span>
	    </span><br>

	    <time property="startDate" datetime="2012-12-07T15:00:00-04:00">
	        Date: 2013-06-07 EST<br>
	        Time: 3:00 p.m.<br>
	    </time>

	    Duration:<time property="duration" datetime="PT3H00M">3h</time><br>
	</span>
```
#### <a id="type-DataSet"></a>DataSet [[schema.org](http://schema.org/Dataset)]
##### Key properties

* publisher -> [Organization](#type-Organization)
* name

##### Examples

Minimum example:
```html
	<span vocab="http://schema.org" typeof="DataSet">

		<span property="publisher" typeof="Organization">
			<span property="legalName">Parliament of Canada - Parlement du Canada</span>
		</span>
		<span property="name">Mean visitors attendance by hour</span>
	</span>
```
Base example:
```html
	<span vocab="http://schema.org" typeof="DataSet">

		<meta property="url" content="http://www.parl.gc.ca/Visitors/example.php?set=mean"/>

		<span property="publisher" typeof="Organization">
			<span property="legalName">Parliament of Canada - Parlement du Canada</span>
		</span>
		<span property="name">Mean visitors attendance by hour</span>

		<i>License:</i>
		<span property="license" tyepof="Webpage">
			<a href="http://opendatacommons.org/licenses/pddl/1.0/">
			<span property="name">ODC Public Domain Dedication and Licence (PDDL)</span>
			</a>
			<meta property="url" content="http://opendatacommons.org/licenses/pddl/1.0/" />
		</span>

	</span>
```
#### <a id="type-DataCatalog"></a>DataCatalog [[schema.org](http://schema.org/DataCatalog)]
##### Key Properties

* publisher -> [Organization](#type-Organization)
* name

##### Examples

Minimum example:
```html
	<span vocab="http://schema.org" typeof="DataCatalog">

		<span property="publisher" typeof="Organization">
			<span property="legalName">Parliament of Canada - Parlement du Canada</span>
		</span>
		<span property="name">Visitor data</span>

	</span>
```
Base example:
```html
	<span vocab="http://schema.org" typeof="DataCatalog">

		<meta property="url" content="http://www.parl.gc.ca/Visitors/example.php"/>

		<span property="publisher" typeof="Organization">
			<span property="legalName">Parliament of Canada - Parlement du Canada</span>
		</span>
		<span property="name">Visitor data</span>


		<span vocab="http://schema.org" typeof="DataSet">

			<meta property="url" content="http://www.parl.gc.ca/Visitors/example.php?set=mean"/>
			<span property="publisher" typeof="Organization">
				<span property="legalName">Parliament of Canada - Parlement du Canada</span>
			</span>
			<span property="name">Mean visitors attendance by hour</span>

		</span>

		<span vocab="http://schema.org" typeof="DataSet">

			<meta property="url" content="http://www.parl.gc.ca/Visitors/example.php?set=average"/>
			<span property="publisher" typeof="Organization">
				<span property="legalName">Parliament of Canada - Parlement du Canada</span>
			</span>
			<span property="name">Average visitors attendance by hour</span>

		</span>

		<span vocab="http://schema.org" typeof="DataSet">

			<meta property="url" content="http://www.parl.gc.ca/Visitors/example.php?set=max"/>
			<span property="publisher" typeof="Organization">
				<span property="legalName">Parliament of Canada - Parlement du Canada</span>
			</span>
			<span property="name">Maximum visitors attendance by hour</span>

		</span>

		<span vocab="http://schema.org" typeof="DataSet">

			<meta property="url" content="http://www.parl.gc.ca/Visitors/example.php?set=min"/>
			<span property="publisher" typeof="Organization">
				<span property="legalName">Parliament of Canada - Parlement du Canada</span>
			</span>
			<span property="name">Minimum visitors attendance by hour</span>

		</span>

		<i>License:</i>
		<span property="license" tyepof="Webpage">
			<a href="http://opendatacommons.org/licenses/pddl/1.0/">
			<span property="name">ODC Public Domain Dedication and Licence (PDDL)</span>
			</a>
			<meta property="url" content="http://opendatacommons.org/licenses/pddl/1.0/" />
		</span>

		Toll-free ( Canada ): <span property="telephone">(866) 599-4999</span><br>
		Telephone :  <span property="telephone">(613) 992-4793</span><br>
		TTY: <span property="telephone">(613) 995-2266</span><br>
		<span property="email"><a href="mailto:info@parl.gc.ca">info@parl.gc.ca</a></span>

	</span>
```
## Key property interactions

Undefined as of yet

## <a id="l2-PropertyStd"></a>Property standards

### <a id="std-CPAG"></a>Canada Post Addressing Guidelines
* http://www.canadapost.ca/tools/pg/manual/pgaddress-e.asp

### <a id="std-CPIDL"></a>Canada Post International Desitination Listing
* http://www.canadapost.ca/tools/pg/manual/PGintdest-e.asp

### <a id="std-AuthEmail"></a>Authoritative email

It would be preferable to have a central authority defining the email address but the [Government Electronic Directory Service ( GEDS )](http://sage-geds.tpsgc-pwgsc.gc.ca/cgi-bin/direct500/eng/TE?FN=index.htm) does not consistently expose email.

Until an authoritative source exists, implementers should ensure any email addresses are fully qualified.

### <a id="std-AuthLegalName"></a>Authoritative legalName

Undefined

### <a id="std-ISO8601"></a>ISO 8601 date time

The Treasury Board mandated ISO 8601 date time such as 2012-12-07T15:00:00-04:00 representing December 7th 2012 at 15:00:00 with a time zone definition of -4 GMT ( EST )

If the timezone is not specified, assume it's local time.

* Treasury Board policy : http://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=18909&section=text#sec9.4
* W3C date time definition : http://www.w3.org/TR/NOTE-datetime
* ISO 8601 date time with time zone or local time will be assumed:
    * http://en.wikipedia.org/wiki/ISO_8601
	* http://en.wikipedia.org/wiki/ISO_8601#Time_zone_designators


## <a id="l2-FullPageSamp"></a>Full page samples 
* Coming soon...

## Known issues

* None

## Notes

* This is an alpha document solely intended for Web Interoperability Working Group review

## Version

* 0.1 Initial draft
<span vocab="http://schema.org" typeof="Person"><span property="givenName">Christopher</span> <span property="familyName">Majewski</span>, <span property="email"><a href="mailto:Christopher.Majewski@NRCan-RNCan.gc.ca">Christopher.Majewski@NRCan-RNCan.gc.ca</a></span></span>

## References
* [HTML data for basic Web page template](https://github.com/wet-boew/wet-boew/wiki/HTML-data-for-basic-Web-page-template)