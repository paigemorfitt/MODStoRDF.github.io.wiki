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



<h1>IMI/provenance</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins>Contains provenance information about the object: [currently] donor information and/or when and how the object was acquired by Whitman College.</dd>
  <dd><ins><font color="brown">Obligation:</font></ins>Recommended</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins>No</dd>
  <dd><ins><font color="brown">Public Field:</font></ins>Yes</dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>
	<ul>
		<li>Free text</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins>N/A</dd>
  <dd><ins><font color="brown">Notes: </font></ins>
	<ul>
		<li>Primarily used for Maxey and Sheehan Collections</li>
		</ul>
	</dd>
  <dd><font color="blue"><i>Field Changes: </i></font>N/A</dd>
</dl>
<dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins>/mods/note</dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>/rdf:RDF/rdf:Description/reg:p60583</dd>
<dl>
	<dt>IMI to MODS</dt>
		<dd>"&lt;note displayLabel=""Provenance""&gt;{{jsonize(cells[""provenance""].value).replace('null', '')}} &lt;/note&gt;"
</dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>&lt;reg:p60583&gt;{{jsonize(cells["provenance"].value).replace('null', '')}}&lt;/reg:p60583&gt;</dd>
</dl>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>10/22/2020</p>
</dl>

</body>
</html