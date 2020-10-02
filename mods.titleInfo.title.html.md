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



<h1>MODS/titleInfo</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>A word, phrase, character, or group of characters, normally appearing in a resource, that names it or the work contained in it.
<a href="https://www.loc.gov/standards/mods/userguide/titleinfo.html">(reference)</a></dd>
  <dd><ins><font color="brown">Attributes: </font></ins>authority; authorityURI; vlaueURI; lang; xml:lang; script; transliteration; altRepGroup; nameTitleGroup; xlink:href; ID; displayLabel; altFormat; contentType; usage; supplied; type; otherType</dd>
  <dd><ins><font color="brown">Subelements: </font></ins>title; subTitle; partNumber; partName; nonSort</dd>
<h2>MODS/titleInfo/title</h2>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>A word, phrase, character, or group of characters that constitutes the chief title of a resource, i.e., the title normally used when citing the resource.

<a href="https://www.loc.gov/standards/mods/userguide/titleinfo.html#title">(reference)</a></dd>
  <dd><ins><font color="brown">Attributes: </font></ins> lang; xml:lang; script; transliteration</dd>
  <dd><ins><font color="brown">Subelements: </font></ins>N/A</dd>
  <dd><ins><font color="brown">XPath:</font></ins>
	<ul>
		<li>/mods/titleInfo/@type="alternative"</li>
		<li>/mods/recordInfo/titleInfo/title</li>
		<li>/mods/titleInfo/title</li>
		<li>/mods/titleInfo/title</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">SOLR:</font></ins>
	<ul>
		<li>mods_titleInfo_alternative_title_lang_eng_ms</li>
		<li>mods_titleInfo_alternative_title_ms</li>
		<li>mods_titleInfo_title_ms</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">IMI Columns: </font></ins>
	<ul>
		<li>title</li>
		<li>nonenglish_title</li>
		</ul>
	</dd>
	<p><font color="red"><i>Last Updated: </i></font>10/02/2020</p>
</dl>

</body>
</html>