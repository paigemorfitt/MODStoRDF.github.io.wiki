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



<h1>[here]</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>A part of a resouce.<a href="http://www.loc.gov/standards/mods/userguide/part.html">(resource)</a></dd>
  <dd><ins><font color="brown">Attributes: </font></ins> lang; xml:lang; script; transliteration; altRepGroup; ID; displayLabel; type; order</dd>
  <dd><ins><font color="brown">Subelements: </font></ins> detail; extent; date; text</dd>
  <dd><ins><font color="brown">XPath:</font></ins>
	<ul>
		<li>/mods/part/detail/number</li>
		<li>/mods/part/detail/@type="volume"</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">SOLR:</font></ins>
	<ul>
		<li>mods_part_detail_volume_number_ms</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">IMI Columns: </font></ins>
	<ul>
		<li>volume</li>
		</ul>
	</dd>
	<p><font color="red"><i>Last Updated: </i></font>10/12/2020</p>
</dl>

</body>
</html>