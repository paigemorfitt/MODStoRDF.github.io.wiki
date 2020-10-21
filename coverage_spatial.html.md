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



<h1>IMI/coverage_spatial</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins>Geographic subject headings</dd>
  <dd><ins><font color="brown">Obligation:</font></ins> Recommended, if applicable</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> Yes</dd>
  <dd><ins><font color="brown">Public Field:</font></ins>Yes</dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>
	<ul>
		<li>Free-text</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins>LCSH, GNIS, Getty Geographic Names, MARC GAC  , local geographic names list </dd>
  <dd><ins><font color="brown">Notes: </font></ins>
	<ul>
		<li>In tandem with IMI/keywords</li>
		<li>Revisit when know more about islandora 8 entities/taxonomies work / when have more guidance</li>
		</ul>
	</dd>
  <dd><font color="blue"><i>Field Changes: </i></font>N/A</dd>
</dl>
<dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins> /mods/subject/geographic</dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>/rdf:RDF/dc:spatial</dd>
<dl>
	<dt>IMI to MODS</dt>
		<dd>"&lt;subject displayLabel=""Spatial Coverage""&gt; &lt;geographic&gt;{{jsonize(cells[""coverage_spatial""].value).replace('null', '')}} &lt;/geographic&gt;&lt;/subject&gt;"
</dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>&lt;dc:spatial&gt;{{jsonize(cells["coverage_spatial"].value).replace('null', '')}}&lt;/dc:spatial&gt;</dd>
</dl>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>10/21/2020</p>
</dl>

</body>
</html>