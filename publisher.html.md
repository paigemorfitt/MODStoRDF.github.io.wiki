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



<h1>IMI/publisher</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins>the name of the entity that published, printed, distributed, released, issued, or produced the resource.  This may be a formal publisher, or for unpublished materials, a university department or other corporate entity.</dd>
  <dd><ins><font color="brown">Obligation:</font></ins> Recommended, if applicable</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> Yes*</dd>
  <dd><ins><font color="brown">Public Field:</font></ins> Yes</dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>
	<ul>
		<li>Free text</li>

	</ul>
  </dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins>Recommended use of controlled heading (ex: LCNAF) ; if no controlled heading is present, format in similar fashion. </dd>
  <dd><ins><font color="brown">Notes: </font></ins>
	<ul>
		<li>*Repeatable, if applicable </li>
		<li>For collection-wide metadata, an umbrella publisher is okay (newspapers)</li>
		<li>For localized publishers, see in-house formatting</li>
		<li>Stick to what is on the resource</li>
		</ul>
	</dd>
  <dd><font color="blue"><i>Field Changes: </i></font>N/A</dd>
</dl>
<dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins> /mods/originInfo/@displayLabel="Publisher"</dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>/rdf:RDF/rdf:Description/madsrdf:pbl</dd>
<dl>
	<dt>IMI to MODS</dt>
		<dd>&lt;originInfo displayLabel="Publisher"&gt;&lt;publisher&gt;{{jsonize(cells["publisher"].value).replace('null', '')}}
&lt;/publisher&gt;&lt;/originInfo&gt;          </dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>&lt;madsrdf:pbl&gt;{{jsonize(cells["publisher"].value).replace('null', '')}}
&lt;/madsrdf:pbl&gt;</dd>
</dl>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>8/19/2020</p>
</dl>

</body>
</html>