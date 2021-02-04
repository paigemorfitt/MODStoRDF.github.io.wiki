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



<h1>IMI/date_issued</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins>Issue date of the newspaper</dd>
  <dd><ins><font color="brown">Obligation:</font></ins> Required</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> No</dd>
  <dd><ins><font color="brown">Public Field:</font></ins>Yes</dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>
	<ul>
		<li>DateFormattingGuidelinesARMINDA</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins>EDTF</dd>
  <dd><ins><font color="brown">Notes: </font></ins>
	<ul>
		<li>Possibly required for newspaper module </li>
		</ul>
	</dd>
  <dd><font color="blue"><i>Field Changes: </i></font>10/12/2020</dd>
</dl>
<dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins> /mods/originInfo/dateIssued</dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>/rdf:RDF/rdf:Description/dc:valid</dd>
<dl>
	<dt>IMI to MODS</dt>
		<dd>&lt;originInfo displayLabel="Date Issued"&gt;&lt;dateIssued&gt;{{jsonize(cells["publication_date"].value).replace('null', '')}}&lt;/dateIssued&gt;</dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>&lt;dc:valid&gt;{{jsonize(cells["date_issued"].value).replace('null', '')}}&lt;/dc:valid&gt;</dd>
</dl>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>10/12/2020</p>
</dl>

</body>
</html>