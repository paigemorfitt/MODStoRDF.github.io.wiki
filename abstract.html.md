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

<h1>IMI/abstract</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins>[here]</dd>
  <dd><ins><font color="brown">Obligation:</font></ins> [here]</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> [here]</dd>
  <dd><ins><font color="brown">Public Field:</font></ins>[here]</dd>
  <dd><ins><font color="brown">Syntax/Formatting: </font></ins>
	<ul>
		<li>[here]</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary: </font></ins>[here]</dd>
  <dd><ins><font color="brown">Notes: </font></ins>
	<ul>
		<li>[here]</li>
		</ul>
	</dd>
  <dd><font><ins>Field Changes:</ins> </font>[here]</dd>
</dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath: </font></ins>[here]</dd>
		<dd> <ins><font color="brown">RDF XPath: </font></ins>[here]</dd>
</dl>
<dl>
	<dt>IMI to MODS</dt>
		<dd>&lt;abstract displayLabel="Abstract" type="html"&gt;	{{jsonize(cells["abstract"].value).replace('null', '')}}&lt;/abstract&gt;</dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>&lt;dc:abstract&gt;{{jsonize(cells["abstract"].value).replace('null', '')}}	&lt;/dc:abstract&gt;</dd>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>8/10/2020</p>
</dl>
</body>
</html>