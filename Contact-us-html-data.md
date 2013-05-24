# Event - Implementation guide draft 
##	Business example: Contact us page

Individual contacts, or more specifically people, in a contact us page.

##	Event data: HTML data mark-up
```HTML
<!doctype html>
<html>
<head>
<title>title</title>
</head>
<body>

<p vocab="http://schema.org" typeof="Person">
    <span property="givenName">Jeremy</span> <span property="additional"></span> <span property="familyName">Shada</span>
 
   <span property="location" typeof="Place">
        <span property="address" typeof="PostalAddress">
            <span property="streetAddress">240, Sparks Street</span>,<br>
            <span property="addressLocality">Ottawa</span>,<br>
            <span property="addressRegion">Ontario</span><br>
        </span>
    </span>

    <span property="telephone">(888) 123-4567</span><br>
    <span property="email"><a href="mailto:john-doe@xyz.edu">finn@adtime.com</a></span>
</p>

<hr>

<p vocab="http://schema.org" typeof="Person">
    <span property="givenName">John</span> <span property="additional"></span> <span property="familyName">DiMaggio</span>
 
    <span property="location" typeof="Place">
        <span property="address" typeof="PostalAddress">
            <span property="streetAddress">240, Sparks Street</span>,<br>
            <span property="addressLocality">Ottawa</span>,<br>
            <span property="addressRegion">Ontario</span><br>
        </span>
    </span>

    <span property="telephone">(888) 765-4321</span><br>
    <span property="email"><a href="mailto:john-doe@xyz.edu">jake@adtime.com</a></span>
</p>

</body>
</html>
```

##	Specific rules for each element:

### description
```HTML
<span property="description">Corner Brook, Newfoundland & Labrador City Hall</span><br>
```

#### General instructions for completing
A free-text description of the location of the event.
If the location is a government building or if the building has an official name, the official name of the building must be used.

#### TBS Policy	
#### Namespace

### streetAddress

```HTML
<span property="streetAddress">5, rue Park Street</span>,<br>
```
#### General instructions for completing	Complete street address location.

For guidance, suggest following Canada Post Addressing Guidelines.

http://www.canadapost.ca/tools/pg/manual/pgaddress-e.asp

#### TBS Policy	
#### Namespace

### addressLocality

```HTML
<span property="addressLocality">Corner Brook</span>,<br>
```
#### General instructions for completing
Complete city or town address location.

For guidance, suggest following Canada Post Addressing Guidelines.

http://www.canadapost.ca/tools/pg/manual/pgaddress-e.asp

#### TBS Policy
Standard on Metadata mandates using abbreviations for geographic locations.

#### Namespace
Use NRCan Geographical Names controlled vocabulary.

### addressRegion
```HTML
<span property="addressRegion">Newfoundland and Labrador</span><br>
```

#### General instructions for completing
Complete province or territory address location.

For guidance, suggest following Canada Post Addressing Guidelines.

http://www.canadapost.ca/tools/pg/manual/pgaddress-e.asp

#### TBS Policy
Standard on Metadata mandates using abbreviations for geographic locations.

#### Namespace
Use NRCan Geographical Names controlled vocabulary.

### startDate

```HTML
<time property="startDate" datetime="2012-12-07T15:00:00-04:00">
	Date: 2012-12-07<br>
	Time: 3:00 p.m.<br>
</time>
```
#### General instructions for completing
ISO 8601 date time such as 2012-12-07T15:00:00-04:00 representing December 7th 2012 at 15:00:00 with a time zone definition of -4 GMT ( EST ) 

#### TBS Policy
* TBS requirement : http://www.tbs-sct.gc.ca/pol/doc-eng.aspx?id=18909&section=text#sec9.4
* W3 date time definition : http://www.w3.org/TR/NOTE-datetime
* ISO 8601 date time with time zone or local time will be assumed: http://en.wikipedia.org/wiki/ISO_8601 & * http://en.wikipedia.org/wiki/ISO_8601#Time_zone_designators

#### Namespace, if applicable	

### duration

```HTML
<time property="duration" datetime="PT3H00M">3h</time><br>
```

#### General instructions for completing
* ISO 8601 duration such as PT3H00M for 3 hours or PT6H35M for 6 hours and 35 minutes.
* TBS requirement : http://en.wikipedia.org/wiki/ISO_8601#Durations
* ISO 8601 duration definition : http://en.wikipedia.org/wiki/ISO_8601#Durations

#### Namespace

