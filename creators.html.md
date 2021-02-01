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
<h1>IMI/creators</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins>  Identifies the entity/entities primarily responsible for making the resource</dd>
  <dd><ins><font color="brown">Obligation:</font></ins>  Required, if applicable</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> Yes</dd>
  <dd><ins><font color="brown">Public Field:</font></ins>Yes</dd>
  <dd><ins><font color="brown">Front-end name:</font></ins>Creator(s)</dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>
	<ul>
		<li>Free text /  RDA 19.2</li>
		<li>Personal name: LastName, FirstName MiddleName (or Initial)</li>
		<li>For multiple authors, separate with semicolon with no space trailing.</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins> LCNAF, VIAF, my.whitman, local names</dd>
  <dd><ins><font color="brown">Notes: </font></ins>
	<ul>
		<li>Provide as much known information as possible (either provided on resource or found elsewhere)</li>
		<li>Separate repeated terms consistently (with semicolon)</li>
		<li>If names are not found in a controlled vocabulary, format personal names Renamed field. - Renamed from authors to creatorsas  Lastname , Firstname according to RDA/DACS</li> 
		<li>If name(s) of creator(s) is not known, see master spreadsheet guidelines for specific details </li>
		<li>No distinguishing between Private and Corporate creators</li>
		<li>Do birthdate or death date unless to disambiguate identical named individuals </li>
		<li>Specific roles are added in parentheses if needed/desired</li>
		</ul>
	</dd>
  <dd><font color="blue"><i>Field Changes: </i></font>Former IMI field name: authors</dd>
</dl>
<dl>
    <dt><b>Location</b></dt>
		<dd> <ins><font color="brown">MODS XPath </font></ins> /mods/name/@displayLabel="Creator(s)"</dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>[foaf:name]/[relators:aut]</dd>
		<dd> <ins><font color="brown">Solr Fields</font></ins>
			<ul>
				<li>mods_name_personal_author_authority_marcrelator_ms: mods_name_personal_author_authority_marcrelator_ms(string)</li>
				<li>mods_name_personal_author_authority_marcrelator_ms: mods_name_personal_author_authority_marcrelator_ms(string)</li>
				<li>mods_name_personal_author_authority_marcrelator_ms: mods_name_personal_author_authority_marcrelator_ms(string)</li>
				<li>mods_name_personal_author_authority_marcrelator_ms: mods_name_personal_author_authority_marcrelator_ms(string)</li>
				<li>mods_name_personal_author_authority_marcrelator_ms: mods_name_personal_author_authority_marcrelator_ms(string)</li>
				<li>mods_name_personal_author_authority_marcrelator_ms: mods_name_personal_author_authority_marcrelator_ms(string)</li>
				<li>mods_name_personal_author_authority_marcrelator_ms: mods_name_personal_author_authority_marcrelator_ms(string)</li>
				<li>mods_name_personal_author_authority_marcrelator_ms: mods_name_personal_author_authority_marcrelator_ms(string)</li>
				<li>mods_name_personal_author_authority_marcrelator_ms: mods_name_personal_author_authority_marcrelator_ms(string)</li>
				<li>mods_name_personal_author_authority_marcrelator_ms: mods_name_personal_author_authority_marcrelator_ms(string)</li>
				<li>mods_name_personal_author_authority_marcrelator_ms: mods_name_personal_author_authority_marcrelator_ms(string)</li>
				<li>mods_name_personal_author_authority_marcrelator_ms: mods_name_personal_author_authority_marcrelator_ms(string)</li>
				<li>mods_name_personal_author_authority_marcrelator_ms: mods_name_personal_author_authority_marcrelator_ms(string)</li>
				<li>mods_name_personal_author_authority_marcrelator_ms: mods_name_personal_author_authority_marcrelator_ms(string)</li>
				<li>mods_name_personal_author_authority_marcrelator_ms: mods_name_personal_author_authority_marcrelator_ms(string)</li>
				<li>mods_name_personal_author_authority_marcrelator_ms: mods_name_personal_author_authority_marcrelator_ms(string)</li>
				<li>mods_name_personal_author_authority_marcrelator_ms: mods_name_personal_author_authority_marcrelator_ms(string)</li>
				<li>mods_name_personal_author_authority_marcrelator_ms: mods_name_personal_author_authority_marcrelator_ms(string)</li>
				<li>mods_name_personal_author_authority_marcrelator_ms: mods_name_personal_author_authority_marcrelator_ms(string)</li>
				<li>mods_name_personal_author_authority_marcrelator_ms: mods_name_personal_author_authority_marcrelator_ms(string)</li>
			</ul>
	</dd>
</dl>
<dl>
	<p><font color="red"><i>Last Updated: </i></font>12/10/2020</p>
</dl>
</body>
</html>