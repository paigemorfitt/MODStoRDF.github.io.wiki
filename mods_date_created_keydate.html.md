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
<h1>date_sort</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins>   Encoded date of creation or publication of the original object that strips out qualifiers and date ranges to allow us to sort on date in ARMINDA  </dd>
  <dd><ins><font color="brown">Obligation:</font></ins>  Required, if applicable</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> No</dd>
  <dd><ins><font color="brown">Public Field:</font></ins> No</dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>
	<ul>
		<li>EDTF according to Date Formatting Guidelines ARMINDA </li>
	</ul>
</dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins>N/A</dd>
  <dd><ins><font color="brown">Notes: </font></ins>N/A</dd>
  <dd><font color="blue"><i>Field Changes: </i></font>Previous name : mods_date_created_keydate</dd>
</dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins> /mods/originInfo/@displayLabel="Date (exact)"</dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>/rdf:RDF/rdf:Description/dc:created</dd>
</dl>
<dl>
	<dt>IMI to MODS</dt>
		<dd>[too many]</dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>&lt;dc:created&gt;{{jsonize(cells["date_sort"].value).replace('null', '')}} 
&lt;/dc:created&gt;</dd>
</dl>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>10/22/2020</p>
</dl>
</body>
</html>