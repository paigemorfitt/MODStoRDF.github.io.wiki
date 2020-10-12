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



<h1>IMI/volume</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins>Volume of newspaper</dd>
  <dd><ins><font color="brown">Obligation:</font></ins> Required</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> No</dd>
  <dd><ins><font color="brown">Public Field:</font></ins>Yes</dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>
	<ul>
		<li>Numeration</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins>N/A</dd>
  <dd><ins><font color="brown">Notes: </font></ins>
	<ul>
		<li>Possibly required for newspaper module</li>
		</ul>
	</dd>
  <dd><font color="blue"><i>Field Changes: </i></font>N/A</dd>
</dl>
<dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins> /mods/part/detail/number</dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>/rdf:RDF/schema:volumeNumber</dd>
<dl>
	<dt>IMI to MODS</dt>
		<dd>&lt;part&gt;&lt;detail type="volume"&gt;&lt;number&gt;{{jsonize(cells["volnum"].value).replace('null', '')}}&lt;/number&gt;&lt;/detail&gt;&lt;/part&gt;</dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>&lt;schema:volumeNumber&gt;{{jsonize(cells["volnum"].value).replace('null', '')}}&lt;/schema:volumeNumber&gt;</dd>
</dl>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>10/12/2020</p>
</dl>

</body>
</html>