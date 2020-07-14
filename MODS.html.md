<!DOCTYPE html>
<html>

<body>
<style>
table {
  font-family: arial, sans-serif;
  border-collapse: collapse;
  width: 100%;
}

td, th {
  border: 1px solid #E6F4EF;
  text-align: left;
  padding: 8px;
}

tr:nth-child(even) {
;
}
</style>
</head>
<body>
<table style="width:100%">
  <tr>
    <th><a href="index.html">Main page</a></th>
	<th>IMI Columns</th>
    <th><a href="MODS.html">MODS Fields</a></th>
    <th><a href="#">RDF Fields</a></th>
  </tr>
</table>
<table style="width:100%">
  <tr>
    <th><a href="index.html">Main page</a></th>
	<th><a href="IMI.html">IMI Columns</a></th>
    <th>MODS Fields</th>
    <th><a href="#">RDF Fields</a></th>
  </tr>
</table>

<h1>IMI Columns</h1
<p><id="top">MODS Rules</id></p>
<table>
    <tr>
        <th><a href="#abstract">abstract</a></th>
        <th>accessCondition</th>
        <th>genre</th>
        <th>identifier</th>
   </tr>
   <tr>
		<th>language</th>
		<th>location</th>
		<th>name</th>
		<th>note</th>
   </tr>
   <tr>
		<th>originInfo</th>
		<th>part</th>
		<th>place</th>
		<th>physicalDescription</th>
   </tr>
   <tr>
		<th>recordInfo</th>
		<th>relatedItem</th>
		<th>subject</th>
		<th>title</th>
	</tr>
	<tr>
		<th>typeOfResource</th>
	</tr>


<table style="width:100%">
<h1><id="abstract">abstract</id></h1>
	<tr>
		<th>Definition</th>
		<th>A summary of the content of the resource</th>
	</tr>
	<tr>
		<th>Attributes</th>
		<th> type; displayLabel; shareable; altRepGroup; altFormat; contentType; xlink; lang; xml:lang; script; transliteration</th>
	</tr>
	<tr>
		<th>Subelements</th>
		<th>N/A</th>
	</tr>
	<tr>
		<th>XPath</th>
		<th>
             <ul>
                <li>/mods/abstract/@displayLabel="Abstract"</li>
                <li>/mods/abstract/@displayLabel="Description"</li>
                <li>/mods/abstract</li>
            </ul>
		</th>
	</tr>
	<tr>
		<th>SOLR</th>
		<th>
            <ul>
				<li>mods_abstract_ms</li>
                <li>mods_abstract_displayLabel_ms</li>
                <li>mods_abstract_html_displayLabel_ms</li>
            <ul>
        </th>
	</tr>
</table>
<p><a href="#top">top</a></p>




</body>
</html>