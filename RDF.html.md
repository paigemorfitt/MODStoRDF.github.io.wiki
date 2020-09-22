<!DOCTYPE html>
<html>

<body>

</head>
<body>
<table style="width:100%">
  <tr>
    <th><a href="index.html">Main page</a></th>
	<th><a href="IMI.html">IMI Columns</a></th>
    <th><a href="MODS.html">MODS Fields</a></th>
    <th><a href="RDF.html">RDF Fields</a></th>
  </tr>
</table>

<h1>RDF Rules</h1>
<h2><id="top">Dubln Core</id></h2>
<table>
    <tr>
        <th><a href="#abstract">abstract</a></th>
        <th><a href="#accessRights">accessRights</a></th>
        <th>alternative</th>
        <th>created</th>
   </tr>
   <tr>
		<th>date</th>
		<th><a href="#extent">extent</a></th>
		<th><a href="#identifier">identifier</a></th>
		<th>isPartOf</th>
   </tr>
   <tr>
		<th>language</th>
		<th>subject</th>
		<th>title</th>
		<th>type</th>
   </tr>
</table>
<h2><id="top">RDAU Core</id></h2>
<table>
    <tr>
		<th>rdau:P60324</th>
        <th><a href="#P60496">rdau:P60496</a></th>
        <th>rdau:P60514</th>
        <th><a href="">rdau:P60101</a></th>
   </tr>
   <tr>
		<th><a href="#P60526">rdau:P60526</a></th>
	</tr>
</table>
<h2><id="top">Library of Congress Relator</id></h2>
<table>
    <tr>
        <th><a href="#aut">relators: aut</a></th>
        <th>realtors:csp</th>
        <th><a href="#ctb">relators:ctb</a></th>
        <th><a href="#ths">relators:ths</a></th>
   </tr>
</table>
<h2><id="top">Schema.org</id></h2>
<table>
    <tr>
        <th><a href="#">schema:availabilityStarts</a></th>
		<th><a href="#contentLocation">schema:contentLocation</a></th>
        <th><a href="#department">schema:department</a></th>
	</tr>
	<tr>
		<th><a href="#genre">schema:genre</a></th>
        <th>schema:license</th>
	</tr>
   </tr>
</table>


<table style="width:100%">
<h1 id="abstract">dc:abstract</h1>
	<tr>
		<th>Definition</th>
		<th>A summary of the resource</th>
	</tr>
	<tr>
		<th>Domain</th>
		<th>N/A</th>
	</tr>
	<tr>
		<th>Range</th>
		<th>Literal</th>
	</tr>
	<tr>
		<th>XPath</th>
		<th>/rdf:RDF/rdf:Description/dc:abstract</th>
	</tr>
	<tr>
		<th>IMI Column</th>
		<th>abstract[description] ; abstract[abstract]</th>
	</tr>
</table>

<p><a href="#top">top</a></p>

<table style="width:100%">
<h1 id="accessRIghts">dc:accessRights</h1>
	<tr>
		<th>Definition</th>
		<th>Information about who can access the resource or an indication of its security status.</th>
	</tr>
	<tr>
		<th>Domain</th>
		<th>N/A</th>
	</tr>
	<tr>
		<th>Range</th>
		<th>RightsStatement</th>
	</tr>
	<tr>
		<th>XPath</th>
		<th>/rdf:RDF/rdf:Description/dc:accessRights</th>
	</tr>
	<tr>
		<th>IMI Column</th>
		<th>access_condition</th>
	</tr>
</table>
<p><a href="#top">top</a></p>

<p>Updated:7/17/2020</p>
<table style="width:100%">
<h1 id="extent">dc:extent</h1>
	<tr>
		<th>Definition</th>
		<th>The size or duration of the resource..</th>
	</tr>
	<tr>
		<th>Domain</th>
		<th>N/A</th>
	</tr>
	<tr>
		<th>Range</th>
		<th>SizeOrDuration</th>
	</tr>
	<tr>
		<th>XPath</th>
		<th>//mods/physicalDescription/extent</th>
	</tr>
	<tr>
		<th>IMI Column</th>
		<th>extent</th>
	</tr>
</table>
<p>Updated:9/22/2020</p>


<table style="width:100%">
<h1 id="identifier">dc:identifier</h1>
	<tr>
		<th>Definition</th>
		<th>An unambiguous reference to the resource within a given context.</th>
	</tr>
	<tr>
		<th>Domain</th>
		<th>N/A</th>
	</tr>
	<tr>
		<th>Range</th>
		<th>Literal</th>
	</tr>
	<tr>
		<th>XPath</th>
		<th>/rdf:RDF/rdf:Description/dc:identifier</th>
	</tr>
	<tr>
		<th>IMI Column</th>
		<th>context_key</th>
	</tr>
</table>

<p><a href="#top">top</a></p>

<p>Updated:7/29/2020</p>

<table style="width:100%">
<h1 id="aut">relators:aut</h1>
	<tr>
		<th>Definition</th>
		<th>A person, family, or organization responsible for creating a work that is primarily textual in content, regardless of media type (e.g., printed text, spoken word, electronic text, tactile text) or genre (e.g., poems, novels, screenplays, blogs). Use also for persons, etc., creating a new work by paraphrasing, rewriting, or adapting works by another creator such that the modification has substantially changed the nature and content of the original or changed the medium of expression</th>
	</tr>
	<tr>
		<th>Label</th>
		<th>Author</th>
	</tr>
	<tr>
		<th>XPath</th>
		<th>/rdf:RDF/rdf:Description/madsrdf:aut</th>
	</tr>
	<tr>
		<th>IMI Column</th>
		<th>authors</th>
	</tr>
</table>
<p><a href="#top">top</a></p>

<p>Updated:7/23/2020</p>
<table style="width:100%">
<h1 id="P60496">rdau:P60496</h1>
	<tr>
		<th>Definition</th>
		<th>Relates a resource to limitations placed on access to a resource</th>
	</tr>
	<tr>
		<th>Label: </th>
		<th>has restrictions on access </th>
	</tr>
	<tr>
		<th>XPath: </th>
		<th>/rdf:RDF/rdf:Description/reg:p60496</th>
	</tr>
	<tr>
		<th>IMI Column</th>
		<th>access_condition</th>
	</tr>
</table>
<p><a href="#top">top</a></p>
<p>Updated:8/21/2020</p>
<table style="width:100%">
<h1 id="P60526">rdau:P60526</h1>
	<tr>
		<th>Definition</th>
		<th>"Relates a resource to a date or range of dates on which a conference, congress, meeting, exhibition, fair, festival, etc., was held."</th>
	</tr>
	<tr>
		<th>Label: </th>
		<th>has date of conference </th>
	</tr>
	<tr>
		<th>XPath: </th>
		<th>/rdf:RDF/rdf:Description/reg:p60526</th>
	</tr>
	<tr>
		<th>IMI Column</th>
		<th>conference_year</th>
	</tr>
</table>
<p><a href="#top">top</a></p>
<p>Updated:7/28/2020</p>

<table style="width:100%">

<h1 id="ctb">relators:ctb</h1>
	<tr>
		<th>Definition: </th>
		<th>A person, family or organization responsible for making contributions to the resource. This includes those whose work has been contributed to a larger work, such as an anthology, serial publication, or other compilation of individual works. If a more specific role is available, prefer that, e.g. editor, compiler, illustrator </th>
	</tr>
	<tr>
		<th>Label: </th>
		<th>Contributor</th>
	</tr>
	<tr>
		<th>XPath: </th>
		<th>/rdf:RDF/rdf:Description/madsrdf:ctb</th>
	</tr>
	<tr>
		<th>IMI Column: </th>
		<th>contributor</th>
	</tr>
</table>
<p><a href="#top">top</a></p>

<p>Updated:7/29/2020</p>

<table style="width:100%">

<h1 id="ths">relators:ths</h1>
	<tr>
		<th>Definition</th>
		<th>A person under whose supervision a degree candidate develops and presents a thesis, mémoire, or text of a dissertation</th>
	</tr>
	<tr>
		<th>Label</th>
		<th>Theses Advisor</th>
	</tr>
	<tr>
		<th>XPath</th>
		<th>/rdf:RDF/rdf:Description/madsrdf:ths</th>
	</tr>
	<tr>
		<th>IMI Column</th>
		<th>advisor1</th>
	</tr>
</table>
<p><a href="#top">top</a></p>

<p>Updated:7/23/2020</p>
<table style="width:100%">

<h1 id="contentLocation">schema:contentLocation</h1>
	<tr>
		<th>Definition</th>
		<th>The location depicted or described in the content. For example, the location in a photograph or painting.
	</tr>
	<tr>
		<th>Label</th>
		<th>N/A</th>
	</tr>
	<tr>
		<th>XPath</th>
		<th>/rdf:RDF/rdf:Description/schema:contentLocation</th>
	</tr>
	<tr>
		<th>IMI Column</th>
		<th>campus_location</th>
	</tr>
</table>
<p><a href="#top">top</a></p>

<p>Updated: 9/22/2020</p>


<table style="width:100%">

<h1 id="department">schema:department</h1>
	<tr>
		<th>Definition</th>
		<th>A relationship between an organization and a department of that organization, also described as an organization (allowing different urls, logos, opening hours). For example: a store with a pharmacy, or a bakery with a cafe.</th>
	</tr>
	<tr>
		<th>Label</th>
		<th>Department</th>
	</tr>
	<tr>
		<th>XPath</th>
		<th>/rdf:RDF/rdf:Description/schema:department</th>
	</tr>
	<tr>
		<th>IMI Column</th>
		<th>department</th>
	</tr>
</table>
<p><a href="#top">top</a></p>

<p>Updated:7/29/2020</p>

<table style="width:100%">

<h1 id="department">schema:genre</h1>
	<tr>
		<th>Definition</th>
		<th>Genre of the creative work, broadcast channel or group.</th>
	</tr>
	<tr>
		<th>Label</th>
		<th>N/A</th>
	</tr>
	<tr>
		<th>XPath</th>
		<th>/rdf:RDF/rdf:Description/schema:genre</th>
	</tr>
	<tr>
		<th>IMI Column</th>
		<th>genre</th>
	</tr>
</table>
<p><a href="#top">top</a></p>
<p>Updated:9/22/2020</p>
</body>
</html>