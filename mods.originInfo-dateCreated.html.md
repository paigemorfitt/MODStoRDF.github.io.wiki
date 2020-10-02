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
  <dd><ins><font color="brown">XPath</font></ins>
		<ul>
			<li>/mods/originInfo</li>
		</ul>
  </dd>
  <dd><ins><font color="brown">SOLR</font></ins>
		<ul>
			<li>N/A</li>
		</ul>
  </dd>
  
<h2 id="dateOther">MODS/originInfo/dateCreated</h2>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition</font></ins>The date of creation of the resource.<a href="https://www.loc.gov/standards/mods/userguide/origininfo.html#datecreated">(resource)</a>
</dd>
  <dd><ins><font color="brown">Attributes</font></ins>encoding; point; keyDate; qualifier; lang; xml:lang; script; transliteration</dd>
  <dd><ins><font color="brown">Subelements:</font></ins>N/A</dd>
  <dd><ins><font color="brown">XPath</font></ins></dd>
	<ul>
		<li>/mods/originInfo/dateOther</li>
		<li>/mods/originInfo/dateCreated</li>
		<li>/mods/originInfo/@displayLabel="Date (exact)"</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">SOLR</font></ins>
		<ul>
			<li>mods_originInfo_dateCreated_ms</li>
			<li>mods_originInfo_encoding_edtf_keyDate_yes_dateCreated_ms</li>
			<li>mods_originInfo_encoding_marc_keyDate_yes_point_end_qualifier_approximate_dateCreated_ms</li>
			<li>mods_originInfo_encoding_marc_keyDate_yes_point_start_qualifier_approximate_dateCreated_ms</li>
			<li>mods_originInfo_encoding_marc_keyDate_yes_point_start_qualifier_questionable_dateCreated_ms</li>
			<li>mods_originInfo_encoding_marc_keyDate_yes_qualifier_approximate_dateCreated_ms</li>
			<li>mods_originInfo_encoding_marc_keyDate_yes_qualifier_questionable_dateCreated_ms</li>
			<li>mods_originInfo_encoding_w3cdtf_keyDate_yes_dateCreated_ms</li>
			<li>mods_originInfo_keyDate_yes_dateCreated_ms</li>
			<li>mods_originInfo_keyDate_yes_point_end_dateCreated_ms</li>
			<li>mods_originInfo_keyDate_yes_point_start_dateCreated_ms</li>
			<li>mods_originInfo_keyDate_yes_point_start_qualifier_approximate_dateCreated_ms</li>
			<li>mods_originInfo_keyDate_yes_point_end_qualifier_approximate_dateCreated_ms</li>
			<li>mods_originInfo_keyDate_yes_qualifier_approximate_dateCreated_ms</li>
		</ul>
  </dd> 
  <dd><ins><font color="brown">IMI Columns</font></ins>
	<ul>
		<li>date_created_keydate</li>
		</ul>
	</dd>
</dl>
<dl>
	<p><font color="red"><i>Last Updated: </i></font>10/02/2020</p>
</dl>

</body>
</html>