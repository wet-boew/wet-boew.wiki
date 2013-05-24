# Event - Implementation guide draft 
##	Business example: CIC citizenship ceremonies

Here's the context, I want to mark up the ceremony data my department has on its site:
http://www.cic.gc.ca/citcer/english/search_recherche_eng.aspx
##	Event data: HTML data mark-up
```HTML
<!doctype html>
<html>
<head>
<title>title</title>
</head>
<body>

<p vocab="http://schema.org" typeof="Event">
    Location: 
    <span property="location" typeof="Place">
        <span property="description">Corner Brook, Newfoundland & Labrador City Hall</span><br>
        <span property="address" typeof="PostalAddress">
            <span property="streetAddress">5, rue Park Street</span>,<br>
            <span property="addressLocality">Corner Brook</span>,<br>
            <span property="addressRegion">Newfoundland and Labrador</span><br>
        </span>
    </span>

    <time property="startDate" datetime="2012-12-07T15:00:00-04:00">
        Date: 2012-12-07<br>
        Time: 3:00 p.m.<br>
    </time>
    Duration:<time property="duration" datetime="PT3H00M">3h</time><br>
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
Namespace, if applicable	

### streetAddress

```HTML
<span property="streetAddress">5, rue Park Street</span>,<br>
```

Element	streetAddress
General instructions for completing	Complete street address location.

For guidance, suggest following Canada Post Addressing Guidelines.

TBS Policy	
Namespace, if applicable	CANDA POSTS ADDRESSING GUIDELINES


```HTML
<span property="addressLocality">Corner Brook</span>,<br>
```

Element	addressLocality
General instructions for completing	Complete city or town address location.

For guidance, suggest following Canada Post Addressing Guidelines.

TBS Policy	Standard on Metadata mandates using abbreviations for geographic locations.
Namespace, if applicable	Use NRCan Geographical Names controlled vocabulary.


```HTML
<span property="addressRegion">Newfoundland and Labrador</span><br>
```

Element	addressRegion
General instructions for completing	Complete province or territory address location.

For guidance, suggest following Canada Post Addressing Guidelines.

TBS Policy	Standard on Metadata mandates using abbreviations for geographic locations.
Namespace, if applicable	Use NRCan Geographical Names controlled vocabulary.



```HTML
<time property="startDate" datetime="2012-12-07T15:00:00-04:00">
	Date: 2012-12-07<br>
	Time: 3:00 p.m.<br>
</time>
```

Element	startDate
General instructions for completing	ISO 8601 date time such as 2012-12-07T15:00:00-04:00 representing December 7th 2012 at 15:00:00 with a time zone definition of -4 GMT ( EST ) 
TBS Policy	TBS requirement 
W3 date time definition
ISO 8601 date time with time zone or local time will be assumed

Namespace, if applicable	


```HTML
<time property="duration" datetime="PT3H00M">3h</time><br>
```

Element	duration
General instructions for completing	ISO 8601 duration such as PT3H00M for 3 hours or PT6H35M for 6 hours and 35 minutes.

TBS Policy	TBS requirement 
ISO 8601 duration definition

Namespace, if applicable	



