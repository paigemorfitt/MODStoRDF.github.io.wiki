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



<h1>IMI/permanent_url</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins>Unique url identifier</dd>
  <dd><ins><font color="brown">Obligation:</font></ins> Required</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> No</dd>
  <dd><ins><font color="brown">Public Field:</font></ins>Yes</dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>
	<ul>
		<li>URL</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins>N/A</dd>
  <dd><ins><font color="brown">Notes: </font></ins>
	<ul>
		<li>N/A</li>
		</ul>
	</dd>
  <dd><font color="blue"><i>Field Changes: </i></font>N/A</dd>
</dl>
<dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins>
		<li>/mods/identifier</li>
		<li>/mods/identifier/@displayLabel="Permanent URL"</li>
	  </dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>/rdf:RDF/rdf:Description/reg:p60919</dd>
<dl>
	<dt>IMI to MODS</dt>
		<dd>&lt;identifier displayLabel="Permanent URL" type="uri"&gt;{{jsonize(cells["permanent_url"].value).replace('null', '')}}&lt;/identifier&gt;
</dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>"&lt;rdau:p60919&gt;{{jsonize(cells[""permanent_url""].value).replace('null', '')}} 
&lt;/rdau:p60919&gt;"
</dd>
</dl>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>10/08/2020</p>
</dl>

</body>
</html>