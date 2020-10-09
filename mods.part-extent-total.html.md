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



<h1>MODS/part</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>A part of a resouce.<a href="www.loc.gov/standards/mods/userguide/part.html">(reference)</a></dd>
  <dd><ins><font color="brown">Attributes: </font></ins> lang; xml:lang; script; transliteration; altRepGroup; ID; displayLabel; type; order</dd>
  <dd><ins><font color="brown">Subelements: </font></ins> detail; extent; date; text</dd>
<h2>MODS/extent</h2>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>Contains the measured units making up the part.<a href="http://www.loc.gov/standards/mods/userguide/part.html#extent">(reference)</a></dd>
  <dd><ins><font color="brown">Attributes: </font></ins> unit</dd>
  <dd><ins><font color="brown">Subelements: </font></ins> start; end; total; list</dd>
<h3>MODS/total</h3>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>The total number of units within a part,  in lieu of supplying  start and end units, expressed as a positive integer.<a href="http://www.loc.gov/standards/mods/userguide/part.html#total">(reference)</a></dd>
  <dd><ins><font color="brown">Attributes: </font></ins> N/A</dd>
  <dd><ins><font color="brown">Subelements: </font></ins> N/A</dd>
  <dd><ins><font color="brown">XPath:</font></ins>
	<ul>
		<li>/mods/part/extent/total</li>
		<li>/mods/part</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">SOLR:</font></ins>
	<ul>
		<li>mods_part_extent_total_ms</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">IMI Columns: </font></ins>
	<ul>
		<li>pages</li>
		</ul>
	</dd>
	<p><font color="red"><i>Last Updated: </i></font>10/09/2020</p>
</dl>

</body>
</html>