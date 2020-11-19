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



<h1>MODS/subject</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>A term or phrase representing the primary topic(s) on which a work is focused <a href="https://www.loc.gov/standards/mods/userguide/subject.html">(reference)</a></dd>
  <dd><ins><font color="brown">Attributes: </font></ins>authority; authorityURI; valueURI; lang; xml:lang; scrip; transliteration; altRepGroup; xlink:href; ID; displayLabel; usage</dd>
  <dd><ins><font color="brown">Subelements: </font></ins>topic; geographic; temporal; titleInfo; name; genre; hierarchicalGeographic; cartographic; geographicCode; occupation</dd>
<h2>MODS/topic</h2>
<dl>
  <dt><b>Description</b></dt>
 <dd><ins><font color="brown">Definition: </font></ins>Used as the tag for any topical subjects that are not appropriate in the :geographic:, :temporal:, :titleInfo:, :name:, :genre:, :hierarchicalGeographic:, or :occupation: subelements, or where the type is unknown.<a href="https://www.loc.gov/standards/mods/userguide/subject.html#topic">(reference)</a></dd>
  <dd><ins><font color="brown">Attributes: </font></ins>authority; authorityURI; valueURI; lang; xml:lang; script; transliteration</dd>
  <dd><ins><font color="brown">Subelements: </font></ins>N/A</dd>
  <dd><ins><font color="brown">XPath:</font></ins>
	<ul>
		<li>/mods/subject/topic</li>
		<li>/mods/subject/@displayLabel="Subject Headings"</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">SOLR:</font></ins>
	<ul>
		<li>mods_subject_topic_ms</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">IMI Columns: </font></ins>
	<ul>
		<li>subject_keywords</li>
		</ul>
	</dd>
	<p><font color="red"><i>Last Updated: </i></font>10/02/2020</p>
</dl>

</body>
</html>