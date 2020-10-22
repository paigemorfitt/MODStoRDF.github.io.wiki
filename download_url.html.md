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



<h1>url_external</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use: </font></ins>URL linking file content not hosted in ARMINDA to metadata record, in ARMINDA </dd>
  <dd><ins><font color="brown">Obligation:  </font></ins> Required, if applicable</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> No</dd>
  <dd><ins><font color="brown">Public Field: </font></ins>Yes</dd>
  <dd><ins><font color="brown">Syntax/Formatting: </font></ins>
	<ul>
		<li>URL</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins>N/A</dd>
  <dd><ins><font color="brown">Notes: </font></ins>
	<ul>
		<li>Storage consideration URL. Currently storage is in Google Drive. </li>
		</ul>
	</dd>
  <dd><font color="blue"><i>Field Changes: </i></font>Previous name: download_url</dd>
</dl>
<dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins>
		<li>/mods/location/url</li>
		<li>/mods/relatedItem/url/@type="download_url"</li>
	</dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>/rdf:RDF/rdf:Description/schema:url</dd>
<dl>
	<dt>IMI to MODS</dt>
		<dd>&lt;location&gt;&lt;url type="download_url"&gt;{{jsonize(cells["url_external"].value).replace('null', '')}}&lt;/url&gt;&lt;/location&gt;</dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>&lt;location&gt;&lt;url type=""download_url""&gt;{{jsonize(cells["url_external"].value).replace('null', '')}}&lt;/url&gt;&lt;/location&gt;
</dd>
</dl>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>10/22/2020</p>
</dl>

</body>
</html>