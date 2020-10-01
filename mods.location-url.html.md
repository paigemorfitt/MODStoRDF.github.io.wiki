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



<h1>location</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>Identifies the institution or repository holding the resource, the physical location of the resource, and/or the electronic location in the form of the digital resource in the form of a URL. <a href="https://www.loc.gov/standards/mods/userguide/location.html"> (resource)</a></dd>
  <dd><ins><font color="brown">Attributes: </font></ins>lang; xml:lang; script; transliteration; altRepGroup; displayLabel</dd>
  <dd><ins><font color="brown">Subelements: </font></ins>physicalLocation; shelfLocator; <a href="url">url</a>; holdingSimple; holdingExternal</dd>
  <dd><ins><font color="brown">XPath:</font></ins>
	<ul>
		<li>/mods/location</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">SOLR:</font></ins>
	<ul>
		<li>N/A</li>
	</ul>
  </dd>
	
<h2 id="url">url</h2>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>Contains the Uniform Resource Location of the resource.<a href="https://www.loc.gov/standards/mods/userguide/location.html#url"> (resource)</a></dd>
  <dd><ins><font color="brown">Attributes: </font></ins>lang; xml:lang; script; transliteration; altRepGroup; displayLabel</dd>
  <dd><ins><font color="brown">Subelements: </font></ins>physicalLocation; shelfLocator; <a href="url">url</a>; holdingSimple; holdingExternal</dd>
  <dd><ins><font color="brown">XPath:</font></ins>
	<ul>
		<li>/mods/location/url</li>
		<li>/mods/relatedItem/url/@type="download_url"</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">SOLR:</font></ins>
	<ul>
		<li>mods_location_url_download_url_ms</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">IMI Columns: </font></ins>
	<ul>
		<li>download_url</li>
		</ul>
	</dd>
	<p><font color="red"><i>Last Updated: </i></font>10/01/2020</p>
</dl>

</body>
</html>