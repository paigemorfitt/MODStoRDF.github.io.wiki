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

<h1>nonenglish_title</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins>  [Propose to change the title of this column to it reflects items in this column. Propose to add "alternative titles" to this column, and keep it so specific. ]</dd>
  <dd><ins><font color="brown">Obligation:</font></ins> Optional</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> Yes</dd>
  <dd><ins><font color="brown">Public Field:</font></ins> Yes</dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>Free text</dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins>N/A</dd>
  
  <dd><ins><font color="brown">Notes: </font></ins>N/A</dd>
  
  <dd><font color="blue"><i>Field Changes: </i></font> Renamed field. - Renamed from nonenglish_title to title_alternative </dd>
 
  </dt>

</dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins> /mods/titleInfo/@type="alternative"</dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>/rdf:RDF/rdf:Description/dc:alternative</dd>
</dl>
<dl>
	<dt>IMI to MODS</dt>
		<dd>&lt;titleInfo type="alternative"&gt;&lt;title lang="eng"&gt;{{jsonize(cells["nonenglish_title"].value).replace('null', '')}} 
&lt;/title&gt;&lt;/titleInfo&gt;</dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>&lt;dc:alternative&gt;{{jsonize(cells["nonenglish_title"].value).replace('null', '')}} 
&lt;/dc:alternative&gt;</dd>
</dl>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>8/10/2020</p>
</dl>
</body>
</html>