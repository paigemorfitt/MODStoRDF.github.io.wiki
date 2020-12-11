<!DOCTYPE html>
<html>

<body>
<table style="width:100%">
  <tr>
    <th><a href="index.html">Main page</a></th>
	<th><a href="IMI.html">IMI Columns</a></th>
    <th><a href="MODS.html">MODS Fields</a></th>
    <th><a href="RDF.html">RDF Fields</a></th>
  </tr>
</table>

<h1>MODS/originInfo</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>Information about the origin of the resource, including place of origin or publication, publisher/originator, and dates associated with the resource. <a href="https://www.loc.gov/standards/mods/userguide/origininfo.html"> (resource)</a>
</dd>
  <dd><ins><font color="brown">Attributes: </font></ins>lang; xml:lang; script; transliteration; altrepGroup;displayLabel; eventType</dd>
  <dd><ins><font color="brown">Subelements: </font></ins> place; publisher; dateIssued; dateCreated; dateCaptured; dateValid; dateModified; copyrightDate; dateOther; edition; issuance; frequency</dd>
<h2 id="dateOther">MODS/originInfo/dateOther</h2>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition</font></ins>A date that does not fall into another category but is important to record. <a href="https://www.loc.gov/standards/mods/userguide/origininfo.html#dateother">(resource)</a>
</dd>
  <dd><ins><font color="brown">Attributes</font></ins>encoding; point; keyDate; qualifier; calendar; lang; xml:lang; script; transliteration; type</dd>
  <dd><ins><font color="brown">Subelements:</font></ins>N/A</dd>
  <dd><ins><font color="brown">IMI Columns</font></ins>
	<ul>
		<li>date_display</li>
		<li>date_encoded</li>
		<li>publication_date</li>
		<li>year_graduation</li>
		<li>year_conference</li>
		<li>broad_date (defunct)</li>
		<li>broad_creation_date (defunct)</li>
		<li>date_created(defunct)</li>
		<li>publication_date</li>
		<li>broad_date(defunct)</li>
		</ul>
	</dd>
</dl>
<dl>
	<p><font color="red"><i>Last Updated: </i></font>12/11/2020</p>
</dl>
<dl>
	<dd><b>Related Fields</b></dd>
		<table>
			<tr>
			<td><a href="mods_display_date.html">IMI/date_display</a></td>
			<td><a href="rdf.date.html">RDF/dcterms:date</a></td>
			</tr>
			<tr>
			<td><a href="oai_harvester_date.html">IMI/date_encoded</a></td>
			<td><a href="rdf.p60324.html">RDF/rdau:P60324</a></td>
			</tr>
			<tr>
			<td><a href="conference_year.html">IMI/year_conference</a></td>
			<td><a href="rdf.rdau.p60526.html">RDF/rdau:P60526</a></td>
			</tr>
			<tr>
			<td><a href="graduation_year.html">IMI/year_graduation</a></td>
			<td><a href="rdf.rdau.p60514.html">RDF/rdau:P60514</td>
			</tr>
			<tr>
			<td><a href="publication_date.html">IMI/publication_date</a></td>
			<td><a href="rdf.issue.html">RDF/dcterms:issue</a></td>
			</tr>
		</table>
</dl>
</body>
</html>