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
<h1>oai_harvester_date</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins> Encoded date of creation or publication of the original object with qualifiers and date ranges when applicable</dd>
  <dd><ins><font color="brown">Obligation:</font></ins> Required, if applicable</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> No</dd>
  <dd><ins><font color="brown">Public Field:</font></ins> No</dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>EDTF according to Date Formatting Guidelines ARMINDA</dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins>N/A</dd>
  
  <dd><ins><font color="brown">Notes: </font></ins>EDTF according to Date Formatting Guidelines ARMINDA</dd>
  
  <dd><font color="blue"><i>Field Changes: </i></font> Renamed from oai_harvester_date to date_encoded </dd>
</dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins> /mods/originInfo/@displayLabel="OAI Harvester Date"</dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>/rdf:RDF/rdf:Description/reg:p60324</dd>
</dl>
<dl>
	<dt>IMI to MODS</dt>
		<dd>&lt;originInfo displayLabel="OAI Harvester Date"&gt; 
&lt;dateOther type="oai_harvester_date" encoding="edtf"&gt;{{jsonize(cells["oai_harvester_date"].value).replace('null', '')}} 
&lt;/dateOther&gt;&lt;/originInfo&gt;</dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>&lt;reg:p60324&gt;{{jsonize(cells["oai_harvester_date"].value).replace('null', '')}}&lt;/reg:p60324&gt;</dd>
</dl>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>8/10/2020</p>
</dl>
</body>
</html>