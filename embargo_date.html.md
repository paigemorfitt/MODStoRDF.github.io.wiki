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



<h1>embargo_date</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins>Date of which item is released for public viewing. </dd>
  <dd><ins><font color="brown">Obligation:</font></ins> Required, if applicable</dd>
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
		<li>name will not change in order to allow this field to stand out from other date fields</li>
		</ul>
	</dd>
  <dd><font color="blue"><i>Field Changes: </i></font>N/A</dd>
</dl>
<dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins>
		<li>/mods/originInfo/dateValid</li>
		<li>/mods/originInfo/@displayLabel="Embargo Period"</li>
	  </dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>
			<li>/rdf:RDF/rdf:Description/schema:availabilityStarts</li>
		</dd>
<dl>
	<dt>IMI to MODS</dt>
		<dd>"&lt;originInfo displayLabel=""Embargo Period""&gt; 
&lt;dateValid&gt;%value%&lt;/dateValid&gt; 
&lt;dateValid encoding=""edtf""&gt;{{jsonize(cells[""embargo_date""].value).replace('null', '')}}&lt;/dateValid&gt; 
&lt;dateValid encoding=""w3cdtf""&gt;{{jsonize(cells[""embargo_date""].value).replace('null', '')}}&lt;/dateValid&gt; 
&lt;/originInfo&gt;"
</dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>&lt;schema:availabilityStarts&gt;{{jsonize(cells["embargo_date"].value).replace('null', '')}}&lt;/schema:availabilityStarts&gt;
</dd>
</dl>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>10/09/2020</p>
</dl>

</body>
</html>