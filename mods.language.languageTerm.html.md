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
<h1>MODS/language</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>A designation of the language in which the content of a resource is expressed.<a href="https://www.loc.gov/standards/mods/userguide/language.html">(reference)</a>
</dd>
  <dd><ins><font color="brown">Attributes: </font></ins> lang; xml:lang; script; transliteration; displayLabel; usage; objectPart</dd>
  <dd><ins><font color="brown">Subelements: </font></ins> languageTerm; scriptTerm</dd>
<h2>MODS/languageTerm</h2>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>Contains the textual or coded form for the language of the content of the resource (or of the cataloging, in the case of :languageOfCataloging:)<a href="https://www.loc.gov/standards/mods/userguide/language.html#languageterm">(reference)</a>.</dd>
  <dd><ins><font color="brown">Attributes: </font></ins> authority; authorityURI; valueURI; lang; xml:lang; script; transliteration; altRepGroup; type</dd>
  <dd><ins><font color="brown">Subelements: </font></ins> N/A</dd>
  <dd><ins><font color="brown">XPath:</font></ins>
	<ul>
		<li>/mods/language/languageTerm</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">SOLR:</font></ins>
	<ul>
		<li>mods_language_languageTerm_text_ms: mods_language_languageTerm_text_ms(string)</li>
		<li>mods_language_languageTerm_code_ms: mods_language_languageTerm_code_ms(string)</li>
		<li>mods_language_languageTerm_code_authority_iso639-2b_ms: mods_language_languageTerm_code_authority_iso639-2b_ms(string)</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">IMI Columns: </font></ins>
	<ul>
		<li>language</li>
		</ul>
	</dd>
	<p><font color="red"><i>Last Updated: </i></font>10/12/2020</p>
</dl>

</body>
</html>