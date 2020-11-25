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



<h1>MODS/identifier</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>Contains a unique standard number or code that distinctively identifies a resource. <a href="https://www.loc.gov/standards/mods/userguide/identifier.html"> (resource)</a>
</dd>
  <dd><ins><font color="brown">Attributes: </font></ins>lang; xml:lang; script; transliteration; altRepGroup; displayLabel; typeURI; type; invalid</dd>
  <dd><ins><font color="brown">Subelements: </font></ins>N/A</dd>
  <dd><ins><font color="brown">XPath:</font></ins>
	<ul>
		<li>/mods/identifier/@displayLabel="Accession Number"</li>
		<li>/mods/identifier/@displayLabel="Local Handle"</li>
		<li>/mods/identifier/@displayLabel="Maxey Catalog Number"</li>
		<li>/mods/identifier/@displayLabel="Old Catalog Number"</li>
		<li>/mods/identifier/@displayLabel="Permanent URL"</li>
		<li>/mods/identifier/@displayLabel="Recommended Citation"</li>
		<li>/mods/identifier/@type="filepath"</li>
		<li>/mods/identifier/@type="item identifier"</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">SOLR:</font></ins>
	<ul>
		<li>mods_identifier_uri_displayLabel_ms</li>
		<li>mods_identifier_uri_ms</li>
		<li>mods_identifier_local_ms</li>
		<li>mods_identifier_local_displayLabel_ms</li>
		<li>mods_identifier_uri_ms</li>
		<li>mods_identifier_uri_displayLabel_ms</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">IMI Columns: </font></ins>
	<ul>
		<li>accession_number</li>
		<li>local_handel</li>
		<li>catalog_id</li>
		<li>old_cat_id</li>
		<li>permanent_url</li>
		<li>custom_citation</li>
		<li>recommended_citation</li>
		<li>filepath</li>
		<li>item_identifier</li>
		</ul>
	</dd>
	<p><font color="red"><i>Last Updated: </i></font>11/25/2020</p>
</dl>

</body>
</html>