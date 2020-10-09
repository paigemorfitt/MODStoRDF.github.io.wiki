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



<h1>IMI/production_info</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins>Field that contains information regarding Harper  Joy Theatre production</dd>
  <dd><ins><font color="brown">Obligation:</font></ins> Required, if applicable</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> No</dd>
  <dd><ins><font color="brown">Public Field:</font></ins>Yes</dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>
	<ul>
		<li>Free text</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins>N/A</dd>
  <dd><ins><font color="brown">Notes: </font></ins>
	<ul>
		<li>Contains information from Harper Joy various contributors.</li>
		</ul>
	</dd>
  <dd><font color="blue"><i>Field Changes: </i></font>10/09/2020</dd>
</dl>
<dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins> /mods/abstract</dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>/rdf:RDF/rdf:Description/reg:p60127</dd>
<dl>
	<dt>IMI to MODS</dt>
		<dd>&lt;abstract displayLabel="Production Info"&gt;{{jsonize(cells["production_info"].value).replace('null', '')}} &lt;/abstract&gt;</dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd></dd>
</dl>&lt;reg:p60127&gt;{{jsonize(cells[""production_info""].value).replace('null', '')}}&lt;/reg:p6127&gt;
</dl>
	<p><font color="red"><i>Last Updated: </i></font>10/09/2020</p>
</dl>

</body>
</html>