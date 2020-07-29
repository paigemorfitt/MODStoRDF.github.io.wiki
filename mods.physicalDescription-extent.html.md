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

<h1>MODS/physicalDescription</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>Describes the physical characteristics of the resource. <a href="https://www.loc.gov/standards/mods/userguide/physicaldescription.html"> (resource)</a>
</dd>
  <dd><ins><font color="brown">Attributes: </font></ins>lang; xml:lang; script; transliteration; altRepGroup; displayLabel</dd>
  <dd><ins><font color="brown">Subelements: </font></ins>form ; reformattingQuality; internetMediaType; extent; digitalOrigin; note</dd>
  <dd><ins><font color="brown">XPath</font></ins>
		<ul>
			<li>N/A</li>
		</ul>
  </dd>
  <dd><ins><font color="brown">SOLR</font></ins>
		<ul>
			<li>N/A</li>
		</ul>
  </dd>
  
<h2 id="dateOther">MODS/physicalDescription/extent</h2>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition</font></ins>A statement about the physical extent of the resource, in terms of units of measurement and material.
 <a href="https://www.loc.gov/standards/mods/userguide/physicaldescription.html#extent">(resource)</a>
</dd>
  <dd><ins><font color="brown">Attributes</font></ins>lang; xml:lang; script; transliteration; supplied; unit</dd>
  <dd><ins><font color="brown">Subelements:</font></ins>N/A</dd>
  <dd><ins><font color="brown">XPath</font></ins></dd>
	<ul>
		<li>/mods/physicalDescription/extent</li>
		<li>/mods/physicalDescription/@displayLabel="Number of Artifacts"</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">SOLR</font></ins>
		<ul>
			<li>/mods/physicalDescription/extent</li>
			<li>/mods/physicalDescription/@displayLabel="Number of Artifacts"</li>
		</ul>
  </dd> 
  <dd><ins><font color="brown">IMI Columns</font></ins>
	<ul>
		<li>number_artifacts</li>
		</ul>
	</dd>
  <dd><ins><font color="brown">Note:</font></ins>Metadata remediation includes merging several fields into a mods/extent field.</dd>
</dl>
<dl>
	<p><font color="red"><i>Last Updated: </i></font>7/29/2020</p>
</dl>

</body>
</html>