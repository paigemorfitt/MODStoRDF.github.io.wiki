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

  <h1>conference_year</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins>  Year in which conference took place</dd>
  <dd><ins><font color="brown">Obligation:</font></ins>  Required, if applicable</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> No</dd>
  <dd><ins><font color="brown">Public Field:</font></ins> No</dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>
	<ul>
		<li>EDTF according to Date Formatting Guidelines ARMINDA2</li>
	</ul>
</dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins>N/A</dd>
  
  <dd><ins><font color="brown">Notes: </font></ins>
	<ul>
		<li>For specific use case, see Mastersheet guidelines. </li>
		<li>Used for faceting</li>
		</ul>
	</dd>
  
  <dd><font color="blue"><i>Field Changes: </i></font>Renamed field. - Renamed from conference_year to year_conference</dd>

</dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins> /mods/originInfo/dateOther/@type="conference_year"</dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>/rdf:RDF/rdf:Description/reg:p60526	/rdf:RDF/rdf:Description/reg:p60526</dd>
</dl>
<dl>
	<dt>IMI to MODS</dt>
		<dd>&lt;originInfo displayLabel="Conference Year"&gt; 
&lt;dateOther type="conference_year" encoding="marc"&gt;{{jsonize(cells["conference_year"].value).replace('null', '')}} 
&lt;/dateOther&gt;&lt;/originInfo&gt;</dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>&lt;reg:p60526&gt;{{jsonize(cells["conference_year"].value).replace('null', '')}}&gt;</dd>
</dl>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>8/10/2020</p>
</dl>
</body>
</html>