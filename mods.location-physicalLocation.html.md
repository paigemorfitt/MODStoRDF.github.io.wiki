<!DOCTYPE html>
<html>

<body>
<table style="width:100%">
  <tr>
    <th><a href="index.html">Main page</a></th>
	<th>IMI Columns</th>
    <th><a href="MODS.html">MODS Fields</a></th>
    <th><a href="#">RDF Fields</a></th>
  </tr>
</table>



<h1>MODS/location</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>Identifies the institution or repository holding the resource, the physical location of the resource, and/or the electronic location in the form of the digital resource in the form of a URL. <a href="https://www.loc.gov/standards/mods/userguide/location.html">(reference)</a></dd>
  <dd><ins><font color="brown">Attributes: </font></ins> lang; xml:lang; script; transliteration; altRepGroup; displayLabel</dd>
  <dd><ins><font color="brown">Subelements: </font></ins> physicalLocation; shelfLocator; url; holdingSimple; holdingExternal</dd>
  <dd><ins><font color="brown">XPath:</font></ins>
	<ul>
		<li>mods/location/@displayLabel="Campus Location"</li>
		<li>mods/location</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">SOLR:</font></ins>
	<ul>
		<li>mods_location_displayLabel_ms</li>
	</ul>
  </dd>
</dl>

<h1>MODS/physicalLocation</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>The institution or repository that holds the resource or where it is available.
 <a href="https://www.loc.gov/standards/mods/userguide/location.html#physicallocation">(reference)</a></dd>
  <dd><ins><font color="brown">Attributes: </font></ins> authority; authorityURI; valueURI; lang; xml:lang; script; transliteration; xlink:href; displayLabel; type</dd>
  <dd><ins><font color="brown">Subelements: </font></ins>N/A</dd>
  <dd><ins><font color="brown">XPath:</font></ins>
	<ul>
		<li>mods/location/physicalLocation</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">SOLR:</font></ins>
	<ul>
		<li>mods_location_physicalLocation_ms</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">IMI Columns: </font></ins>
	<ul>
		<li>campus_location</li>
		</ul>
	</dd>
	<p><font color="red"><i>Last Updated: </i></font>[here]</p>
</dl>
</body>
</html>