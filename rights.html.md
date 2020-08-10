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

<h1>rights</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins>Contact information for use by end users who wish to pursue required permissions for publication, dissemination, etc</dd>
  <dd><ins><font color="brown">Obligation:</font></ins> Required</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> No</dd>
  <dd><ins><font color="brown">Public Field:</font></ins>Yes</dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>
	<ul>
		<li>Free text</li>

	</ul>
  </dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins>[here]</dd>
  <dd><ins><font color="brown">Notes: </font></ins>
	<ul>
		<li>N/A</li>
		</ul>
	</dd>
  <dd><font color="blue"><i>Field Changes: </i></font>Renamed from to rights_contact</dd>
</dl>
<dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins> /mods/accessCondition/@displayLabel="Access Rights"</dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>/rdf:RDF/rdf:Description/dc:rights</dd>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>6/23/2020</p>
</dl>
<dl>
	<dt>IMI to MODS</dt>
		<dd>&lt;accessCondition displayLabel="Access Rights"&gt;{{jsonize(cells["rights"].value).replace('null', '')}&lt;/accessCondition&gt;</dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>&lt;dc:rights&gt;{{jsonize(cells["rights"].value).replace('null', '')}}&lt;/dc:rights&gt;</dd>
</dl>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>8/10/2020</p>
</dl>
</body>
</html>