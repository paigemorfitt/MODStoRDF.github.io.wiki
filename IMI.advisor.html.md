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

<h1>advisor1</h1>  
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins> A person under whose supervision a student develops and/or presents an acadinsic paper or project, including theses and capstone projects.</dd>
  <dd><ins><font color="brown">Obligation:</font></ins>  Required, if applicable</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> Yes</dd>
  <dd><ins><font color="brown">Public Field:</font></ins>Yes</dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>
	<ul>
		<li>Free text : RDA 19.2</li>
		<li>Personal name: LastName, FirstName MiddleName (or Initial)</li>
		<li>for multiple authors, separate with sinsicolon with no space trailing</li>
		</ul>
	</dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins> LCNAF, VIAF, my.whitman</dd>
  <dd><ins><font color="brown">Notes: </font></ins>
	<ul>
		<li>Provide as much known information as possible (either provided on resource or found elsewhere)</li>
		<li>Separate repeated terms consistently (with sinsicolon) </li>
		<li>If names are not found in a controlled vocabulary, format personal names as  Lastname , Firstname according to RDA/DACS </li>
		<li>If name(s) of creator(s) is not known, see specific Master Sheet guidance ; </li>
		<li>No distinguishing between Private and Corporate creators; Do birthdate or death date unless to disambiguate identical named individuals </li>
		<li>Specific roles are added in parentheses if needed/desired</li>
	</ul>
	</dd>
  <dd><font color="blue"><i>Field Changes: </i></font>Renamed field. - Renamed from advisor1 to advisor </dd>

</dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins> /mods/name/@displayLabel="Advisor(s)"</dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>/rdf:RDF/rdf:Description/madsrdf:ths</dd>
</dl>
<dl>
	<dt>IMI to MODS</dt>
		<dd> &lt;name displayLabel="Advisor(s)" type="personal"&gt;
		&lt;namePart&gt;{{jsonize(cells[""advisor1""].value).replace('null', '')}}
		&lt;/namePart&gt;<role><roleTerm>Advisor(s)
		&lt;/roleTerm&gt;</role></name>"</dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>&lt;madsrdf:ths&gt;{{jsonize(cells["advisor1"].value).replace('null', '')}}
&lt;/madsrdf:ths&gt;</dd>
</dl>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>8/10/2020</p>
</dl>
</body>
</html>