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



<h1>IMI/bucket</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins>BePress inherited field which indicated the collection --bucket-- an item is associated with</dd>
  <dd><ins><font color="brown">Obligation:</font></ins></dd>
  <dd><ins><font color="brown">Repeatable:</font></ins></dd>
  <dd><ins><font color="brown">Public Field:</font></ins></dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>
	<ul>
		<li></li>
	</ul>
  </dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins></dd>
  <dd><ins><font color="brown">Notes: </font></ins>
	<ul>
		<li>[field under review]</li>
		</ul>
	</dd>
  <dd><font color="blue"><i>Field Changes: </i></font>Previous name: issue</dd>
</dl>
<dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins>/mods/recordInfo/relatedItem/note</dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>[under review]</dd>
<dl>
	<dt>IMI to MODS</dt>
		<dd>"&lt;relatedItem displayLabel=""Issue""&gt;&lt;note type=""issue""&gt;{{jsonize(cells[""issue""].value).replace('null', '')}} &lt;/note&gt;&lt;/relatedItem&gt;"
</dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>[under review]</dd>
</dl>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>10/22/2020</p>
</dl>

</body>
</html>