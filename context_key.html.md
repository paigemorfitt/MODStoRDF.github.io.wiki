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

<h1>context_key</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins> Character string or number that clearly and uniquely identifies a digital object or resource. This field ensures that individual digital objects can be accessed, managed, stored, recalled, and used reliably. </dd>
  <dd><ins><font color="brown">Obligation:</font></ins>  Required</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> No</dd>
  <dd><ins><font color="brown">Public Field:</font></ins> No</dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>
	<ul>
		<li>See collection guidelines for creation protocols</li>
	</ul>
</dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins>See collection guidelines for creation protocols</dd>
  
  <dd><ins><font color="brown">Notes: </font></ins>
	<ul>
		<li>N/A</li>
		</ul>
	</dd>
  <dd><font color="blue"><i>Field Changes: </i></font>Renamed field. - Renamed from context_key to identifier_unique</dd>
</dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins> /mods/identifier/@type="context key"</dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>/rdf:RDF/rdf:Description/dc:identifier</dd>
</dl>
<dl>
	<dt>IMI to MODS</dt>
		<dd>&lt;identifier type="context key"&gt;{{jsonize(cells["context_key"].value).replace('null', '')}}&lt;/identifier&gt;</dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>&lt;dc:identifier&gt;{{jsonize(cells["context_key"].value).replace('null', '')}}&lt;/dc:identifier&gt;</dd>
</dl>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>8/10/2020</p>
</dl>
</body>
</html>