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



<h1>campus_location</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins>Location of art on Whitman College where Sheehan art is displayed or stored.</dd>
  <dd><ins><font color="brown">Obligation:</font></ins> Required</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> No</dd>
  <dd><ins><font color="brown">Public Field:</font></ins>Yes</dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>
	<ul>
		<li>Free text</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins>Local standards (see Archives Master Sheet for guidance).</dd>
  <dd><ins><font color="brown">Notes: </font></ins>
	<ul>
		<li>Only for use with Sheehan Gallery Collection and Sheehan Gallery objects</li>
		<li>Formatting recommendation: [building]-[floor]-[room]</li>
		</ul>
	</dd>
  <dd><font color="blue"><i>Field Changes: </i></font>N/A</dd>
</dl>
<dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins>
		<li>mods/location/@displayLocation="Campus Location"</li>
		<li>mods/location/physicalLocation</li>
	  </dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>rdf:RDF/rdf:Description/schema:contentLocation</dd>
<dl>
	<dt>IMI to MODS</dt>
		<dd>"&lt;location displayLabel=""Campus Location""&gt;&lt;physicalLocation&gt;{{jsonize(cells[""campus_location""].value).replace('null', '')}} &lt;/physicalLocation&gt;&lt;/location&gt;"
</dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>"&lt;schema:contentLocation&gt;{{jsonize(cells[""campus_location""].value).replace('null', '')}}&lt;/schema:contentLocation&gt;"
</dd>
</dl>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>9/21/2020</p>
</dl>

</body>
</html>