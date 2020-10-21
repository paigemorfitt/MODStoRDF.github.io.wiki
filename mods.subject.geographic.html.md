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



<h1>MODS/subject</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>A term or phrase representing the primary topic(s) on which a work is focused.<a href="https://www.loc.gov/standards/mods/userguide/subject.html">(resource)</a></dd>
  <dd><ins><font color="brown">Attributes: </font></ins>authority; authorityURI; valueURI; lang; xml:lang; script; transliteration; altRepGroup; xlink:href; ID; displayLabel; usage</dd>
  <dd><ins><font color="brown">Subelements: </font></ins>topic; geographic; temporal; titleInfo; name; genre; hierarchicalGeographic; cartographics; geographicCode; occupation</dd>
<h2>MODS/geogrpahic</h2>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>Used for simple geographic subject terms (as opposed to hierarchical geographic subjects for which &lt;hierarchicalGeographic&gt; is used).<href="https://www.loc.gov/standards/mods/userguide/subject.html#geographic">(reference)</a></dd>
  <dd><ins><font color="brown">Attributes: </font></ins> authority; authorityURI; valueURI; lang; xml:lang; script; transliteration</dd>
  <dd><ins><font color="brown">Subelements: </font></ins> N/A</dd>
  <dd><ins><font color="brown">XPath:</font></ins>
	<ul>
		<li>/mods/subject/geographic</li>
		<li>/mods/subject/@displayLabel="Spatial Coverage"</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">SOLR:</font></ins>
	<ul>
		<li>mods_subject_geographic_ms</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">IMI Columns: </font></ins>
	<ul>
		<li>coverage_spatial</li>
		</ul>
	</dd>
	<p><font color="red"><i>Last Updated: </i></font>10/21/2020</p>
</dl>

</body>
</html>