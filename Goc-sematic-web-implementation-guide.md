
# GoC Sematic Web Implementation Guide

## Introduction

This document is intended to be an implementation guide for [W3C's "sematic web"](http://www.w3.org/standards/semanticweb/) attribute level extensions.  Included in this guide are descriptions of [core types], their key properties, type examples, general [property standards] and [full page samples].

This document assumes the implementor has a fundemental understanding of the [lite Resource Description Framework (RDFa lite)](http://www.w3.org/TR/rdfa-lite/) and the [schema.org schema.org vocabulary].  Examples are intended to be used directly from this guide but varying from examples either by substraction, modification or extension will require an understanding of proper syntax and useage.  The implementor will also be required to follow [base design choices].

## Base design choices

Interoperability and resiliance of exposed data will rely on a consistent implementation of the structure and the data used for key elements.

### Explicit type definitions

Implicit definitons of elements, and the assumptions there in, can lead to unexpected consequences.  Consistent results from implicit definitons require a more indepth understanding of the technology than requiering explicit tags.

To lower the barrier of entry to consistent results schema.org objects are to be defined, as recomneded, explicitly with use of the "typeof" attribute and proper nesting.

### Strict key definitions

Key properties are the links between objects, the interoperability of exposed data relies on the existance and data consistantancy in those key fields.  Authoritative sources or tight standards will be required for all key fields to ensure consistancy and in turn maximize reliable links.

## Implementation

### Core Types

#### <a id="type-WebPage"></a>WebPage [shema.org](http://schema.org/WebPage)

The WebPage type is intended to expose HTML delivery platform properties.  Exposed properties are fixed as a means to uniquely identify the page, page contents and last modification.  Primary site navigation is also identified with the expectation top tasks will be defined there in starting in WET 4.

##### Sole properties and additional navigational element

* breadcrumb
* mainContentOfPage
* dateModified
* SiteNavigationElement

##### Template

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

#### <a id="type-PostalAddress"></a>PostalAddress [schema.org](http://schema.org/PostalAddress)

Description of a postal address

##### Key Properties

For street address

* [streetAddress](#std-CPAG)
* [addressLocality](#std-CPAG)
* [addressRegion](#std-CPAG)
* [addressCountry](#std-CPIDL)

OR 

For post office Box

* [postOfficeBoxNumber](#std-CPAG)
* [addressLocality](#std-CPAG)
* [addressRegion](#std-CPAG)
* [addressCountry](#std-CPIDL)

##### Examples

Street address

	<span vocab="http://schema.org" typeof="PostalAddress">
		<span property="streetAddress">240, Sparks Street</span>,
		<span property="addressLocality">Ottawa</span>, 
		<span property="addressRegion">ON</span>,
		<span property="addressCountry">CANADA</span>
		<span property="postalCode">K1A 0G6</span>
	</span>

Rural Route

	<span vocab="http://schema.org" typeof="PostalAddress">
		<span property="streetAddress">RR 6 STN Main</span>,
		<span property="addressLocality">Millarville</span>, 
		<span property="addressRegion">AB</span>,
		<span property="addressCountry">CANADA</span>
		<span property="postalCode">T0L 1K0</span>
	</span>

Post office box

	<span vocab="http://schema.org" typeof="PostalAddress">
		<span property="postOfficeBoxNumber">PO BOX 4001 STN A</span>,
		<span property="addressLocality">Ottawa</span>, 
		<span property="addressRegion">ON</span>, 
		<span property="addressCountry">CANADA</span>
		<span property="postalCode">V8X 3X4</span>
	</span>

#### <a id="type-Person"></a>Person [schema.org](http://schema.org/Person)

Description of an individual extendable for biographies, relationships and additional properties as described by schema.org.

##### Key Properties

* [email](#std-AuthEmail)

##### Examples

Minimal contact

	<p vocab="http://schema.org" typeof="Person">
	    <span property="email"><a href="mailto:John.Doe@parl.gc.ca">John.Doe@parl.gc.ca</a></span>		
	</p>

General contact sheet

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


#### <a id="type-Organization"></a>Organization [schema.org](http://schema.org/Organization)

Description of an organization, may be extended to create an architecutre.

##### Key Properties

* [legalName](#std-AuthLegalName)

##### Examples

Minimal description

	<p vocab="http://schema.org" typeof="Organization">
		<span property="legalName">Parliament of Canada - Parlement du Canada</span>
	</p>

Base Example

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

#### <a id="type-Place"></a>Place [schema.org](http://schema.org/Place)

Description of a place, extendable from an office to a conference center with multiple events.

##### Key Properties

* address -> [PostalAddress](#type-PostalAddress)

##### Examples

Base example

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

#### <a id="type-Place"></a>Event [schema.org](http://schema.org/Event)

Description of an event extendable to meetings with atendees to large scale events with performers 

##### Key Properties

* [startDate](#std-ISO8601)
* Location -> [Place](#type-Place) or [PostalAddress](#type-PostalAddress)

##### Examples

Base example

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

#### <a id="type-DataSet"></a>DataSet [schema.org](http://schema.org/Dataset)
##### Key Properties

* publisher -> [Organization](#type-Organization)
* name

##### Examples

Minimum example

	<span vocab="http://schema.org" typeof="DataSet">

		<span property="publisher" typeof="Organization">
			<span property="legalName">Parliament of Canada - Parlement du Canada</span>
		</p>
		<span property="name">Mean visitors attendance by hour</span>

	</span>

Base example

	<span vocab="http://schema.org" typeof="DataSet">

		<meta property="url" content="http://www.parl.gc.ca/Visitors/example.php?set=mean"/>

		<span property="publisher" typeof="Organization">
			<span property="legalName">Parliament of Canada - Parlement du Canada</span>
		</p>
		<span property="name">Mean visitors attendance by hour</span>

		<i>License:</i>
		<span property="license" tyepof="Webpage">
			<a href="http://opendatacommons.org/licenses/pddl/1.0/">
			<span property="name">ODC Public Domain Dedication and Licence (PDDL)</span>
			</a>
			<meta property="url" content="http://opendatacommons.org/licenses/pddl/1.0/" />
		</span>

	</span>

#### <a id="type-DataCatalog"></a>DataCatalog [schema.org](http://schema.org/DataCatalog)
##### Key Properties

* publisher -> [Organization](#type-Organization)
* name

##### Examples

Minimum example

	<span vocab="http://schema.org" typeof="DataCatalog">

		<span property="publisher" typeof="Organization">
			<span property="legalName">Parliament of Canada - Parlement du Canada</span>
		</p>
		<span property="name">Visitor data</span>

	</span>

Base example

	<span vocab="http://schema.org" typeof="DataCatalog">

		<meta property="url" content="http://www.parl.gc.ca/Visitors/example.php"/>

		<span property="publisher" typeof="Organization">
			<span property="legalName">Parliament of Canada - Parlement du Canada</span>
		</p>
		<span property="name">Visitor data</span>


		<span vocab="http://schema.org" typeof="DataSet">

			<meta property="url" content="http://www.parl.gc.ca/Visitors/example.php?set=mean"/>
			<span property="publisher" typeof="Organization">
				<span property="legalName">Parliament of Canada - Parlement du Canada</span>
			</p>
			<span property="name">Mean visitors attendance by hour</span>

		</span>

		<span vocab="http://schema.org" typeof="DataSet">

			<meta property="url" content="http://www.parl.gc.ca/Visitors/example.php?set=average"/>
			<span property="publisher" typeof="Organization">
				<span property="legalName">Parliament of Canada - Parlement du Canada</span>
			</p>
			<span property="name">Average visitors attendance by hour</span>

		</span>

		<span vocab="http://schema.org" typeof="DataSet">

			<meta property="url" content="http://www.parl.gc.ca/Visitors/example.php?set=max"/>
			<span property="publisher" typeof="Organization">
				<span property="legalName">Parliament of Canada - Parlement du Canada</span>
			</p>
			<span property="name">Maximum visitors attendance by hour</span>

		</span>

		<span vocab="http://schema.org" typeof="DataSet">

			<meta property="url" content="http://www.parl.gc.ca/Visitors/example.php?set=min"/>
			<span property="publisher" typeof="Organization">
				<span property="legalName">Parliament of Canada - Parlement du Canada</span>
			</p>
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

## Key Property interactions

Undefined as of yet

## Property Standards

### <a id="std-CPAG"></a>Canada Post Addressing Guidelines
* http://www.canadapost.ca/tools/pg/manual/pgaddress-e.asp

### <a id="std-CPIDL"></a>Canada Post International Desitination Listing
* http://www.canadapost.ca/tools/pg/manual/PGintdest-e.asp

### <a id="std-AuthEmail"></a>Authoritative email

It would be preferable to have a centrail authority defining the email address but the [Government Electronic Directory Service ( GEDS )](http://sage-geds.tpsgc-pwgsc.gc.ca/cgi-bin/direct500/eng/TE?FN=index.htm) does not consistantly expose email.

Till such a time as an an authoritative source exists it's up to the implementor to ensure the email used is fully qualified.

### <a id="std-AuthLegalName"></a>Authoritative legalName

Undefined

### <a id="std-ISO8601"></a>ISO 8601 date time

A TBS mandated ISO 8601 date time such as 2012-12-07T15:00:00-04:00 representing December 7th 2012 at 15:00:00 with a time zone definition of -4 GMT ( EST )

If the timezone is not specified a local time assumption is made.

* TBS Policy : http://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=18909&section=text#sec9.4
* W3 date time definition : http://www.w3.org/TR/NOTE-datetime
* ISO 8601 date time with time zone or local time will be assumed:
    * http://en.wikipedia.org/wiki/ISO_8601
	* http://en.wikipedia.org/wiki/ISO_8601#Time_zone_designators


## Full Page Samples 

## Known Issues

* None

## Notes

* This is an alpha document solely intended for Web Interoperability Working Group review

## Version

* 0.1 Initial draft
<span vocab="http://schema.org" typeof="Person"><span property="givenName">Christopher</span> <span property="familyName">Majewski</span>, <span property="email"><a href="mailto:Christopher.Majewski@NRCan-RNCan.gc.ca">Christopher.Majewski@NRCan-RNCan.gc.ca</a></span></span>
