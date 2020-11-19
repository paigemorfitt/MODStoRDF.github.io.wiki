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

<h1>filepath</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins>Used in ARMIDNA as the filename of object; often times includes in ingest path for field - filename is in path</dd>
  <dd><ins><font color="brown">Obligation:</font></ins> Required, if applicable</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> No</dd>
  <dd><ins><font color="brown">Public Field:</font></ins>No</dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>
	<ul>
		<li>Free-text</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins>See specific Master Sheets for convention guidance </dd>
  <dd><ins><font color="brown">Notes: </font></ins>
	<ul>
		<li>Compound objects excluded </li>
		<li>If object has not been uploaded through IMI, this field may contain only the filename, not the file path including name</li>
		<li>Field will undergo remediation in the future at some point</li>
		</ul>
	</dd>
  <dd><font color="blue"><i>Field Changes: </i></font></dd>
</dl>
<dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins>
	  <li>/mods/identifier/</li>
	  <li>/mods/identifier/@type="filepath"</li>
	  </dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>/rdf:RDF/dc:isversionof</dd>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>11/19/2020</p>
</dl>

</body>
</html>