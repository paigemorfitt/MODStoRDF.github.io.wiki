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

<h1>department</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins> College division in which the item is categorized</dd>
  <dd><ins><font color="brown">Obligation:</font></ins>  Required, if applicable</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> Yes</dd>
  <dd><ins><font color="brown">Public Field:</font></ins> Yes</dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>
	<ul>
		<li>In house: College catalog official names</li>
	</ul>
</dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins>N/A</dd>
  
  <dd><ins><font color="brown">Notes: </font></ins>N/A
	</dd>
  
  <dd><font color="blue"><i>Field Changes: </i></font>N/A</dd>
</dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins> /mods/name/@displayLabel="Major Department or Program"</dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>/rdf:RDF/rdf:Description/schema:department</dd>
</dl>
<dl>
	<dt>IMI to MODS</dt>
		<dd>&lt;name displayLabel="Major Department or Program" type="corporate"&gt;&lt;namePart&gt;{{jsonize(cells["department"].value).replace('null', '')}}&lt;/namePart&gt;&lt;role&gt;&lt;roleTerm&gt;Major Department or Progra&lt;/roleTerm&gt;&lt;/role&gt;&lt;/name&gt;</dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>&lt;schema:department&gt;{{jsonize(cells["department"].value).replace('null', '')}} 
&lt;/schema:department&gt;</dd>
</dl>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>8/10/2020</p>
</dl>
</body>
</html>