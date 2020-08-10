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

<h1>mods_display_date</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins>  Date of creation or publication of original object in human readable format for public viewing</dd>
  <dd><ins><font color="brown">Obligation:</font></ins>  Required, if applicable</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> No</dd>
  <dd><ins><font color="brown">Public Field:</font></ins> Yes</dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>
	<ul>
		<li>EDTF according to Date Formatting Guidelines ARMINDA </li>
	</ul>
</dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins>N/A</dd>
  <dd><ins><font color="brown">Notes: </font></ins>N/A</dd>
  <dd><font color="blue"><i>Field Changes: </i></font>Renamed field . - Rename from mods_display_date to date_display</dd>
</dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins> /mods/originInfo/@displayLabel="Display Date"</dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>/rdf:RDF/rdf:Description/dc:date</dd>
</dl>
<dl>
	<dt>IMI to MODS</dt>
		<dd>&lt;originInfo displayLabel="Display Date"&gt; 
&lt;dateOther type="mods_display_date"&gt;{{jsonize(cells["mods_display_date"].value).replace('null', '')}}&lt;/dateOther&gt; 
&lt;/originInfo&gt;</dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>&lt;dc:date&gt;{{jsonize(cells["mods_display_date"].value).replace('null', '')}} 
&lt;/dc:date&gt;</dd>
</dl>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>8/10/2020</p>
</dl>
</body>
</html>