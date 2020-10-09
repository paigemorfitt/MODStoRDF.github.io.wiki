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



<h1>MODS/originInfo</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>Information about the origin of the resource, including place of origin or publication, publisher/originator, and dates associated with the resource.<a href="http://www.loc.gov/standards/mods/userguide/origininfo.html">(resource)</a></dd>
  <dd><ins><font color="brown">Attributes: </font></ins> lang; xml:lang; script; transliteration; altRepGroup; displayLabel; eventType</dd>
  <dd><ins><font color="brown">Subelements: </font></ins> place; publisher ; dateIssued; dateCreated; dateCaptured; dateValid; dateModified; copyrightDate; dateOther; edition; issuance </dd>
  <h2>MODS/originInfo</h2>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>Name of a place associated with the event.<a href="http://www.loc.gov/standards/mods/userguide/origininfo.html#place">(resource)</a></dd>
  <dd><ins><font color="brown">Attributes: </font></ins> supplied</dd>
  <dd><ins><font color="brown">Subelements: </font></ins>placeTerm</dd>
  <h3>MODS/placeTerm</h3>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>Used to express place in a textual or coded form.<a href="http://www.loc.gov/standards/mods/userguide/origininfo.html#placeterm">(resource)</a></dd>
  <dd><ins><font color="brown">Attributes: </font></ins> authority; authorityURI, valueURI; lang; xml:lang; script; transliteration; type</dd>
  <dd><ins><font color="brown">Subelements: </font></ins> N/A</dd>
  <dd><ins><font color="brown">XPath:</font></ins>
	<ul>
		<li>/mods/originInfo/place/placeTerm</li>
		<li>/mods/originInfo/@displayLabel="City"</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">SOLR:</font></ins>
	<ul>
		<li>mods_originInfo_place_placeTerm_ms</li>
		<li>mods_originInfo_place_placeTerm_text_ms</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">IMI Columns: </font></ins>
	<ul>
		<li>N/A*</li>
		</ul>
	</dd>
	<p><font color="red"><i>Last Updated: </i></font>10/09/2020</p>
	<p>*Collection that utilized this does not have an IMI for this field. Field is generated in TWIG template</p>
</dl>

</body>
</html>