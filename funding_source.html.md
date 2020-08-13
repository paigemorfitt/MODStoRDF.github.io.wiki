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



<h1>IMI/funding_sources</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins>Indicates institution or program that helped to fund research project</dd>
  <dd><ins><font color="brown">Obligation:</font></ins> Required, if applicable</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> No</dd>
  <dd><ins><font color="brown">Public Field:</font></ins>No</dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>
	<ul>
		<li>Free text</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins>Recommended statement structures in local documents</dd>
  <dd><ins><font color="brown">Notes: </font></ins>
	<ul>
		<li>Recommended statement structures in local documents </li>
		</ul>
	</dd>
  <dd><font color="blue"><i>Field Changes: </i></font>grant_information merges into this field</dd>
</dl>
<dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins>
		<ul>
			<li>/mods/name/@displayLabel="Research Source or OCS Program"</li>
			<li>/mods/name/role/roleTerm</li>
		</ul>
	  </dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>/rdf:RDF/rdf:Description/schema:sponsor</dd>
<dl>
	<dt>IMI to MODS</dt>
		<dd>&lt;name displayLabel="Research Source or OCS Program" type="corporate"&gt;
                &lt;namePart&gt;{{jsonize(cells["funding_sources"].value).replace('null', '')}}
&lt;/namePart&gt;&lt;role&gt;&lt;roleTerm&gt;Research Funding Source or OCS Program
                &lt;/roleTerm&gt;&lt;/role&gt;&lt;/name&gt;</dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>&lt;madsrdf:spn&gt;{{jsonize(cells[""funding_sources""].value).replace('null', '')}}
&lt;/madsrdf:spn&gt;</dd>
</dl>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>8/13/2020</p>
</dl>

</body>
</html>