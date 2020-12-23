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



<h1>MODS/relatedItem</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition: </font></ins>Information that identifies other resources related to the one being described <a href="http://www.loc.gov/standards/mods/userguide/relateditem.html">(resource)</a></dd>
  <dd><i>Comment</i>A wrapper element that contains other MODS elemetns</dd>
  <dd><ins><font color="brown">Attributes: </font></ins>xlink:href; ID; displayLabel; type; otherType; otherTypeAUth; otherTypeAuthURI; otherTypeURI</dd>
  <dd><ins><font color="brown">Subelements: </font></ins>titleInfo; name; typeOfResource; genre; originInfo; language; physicalDescription; abstract; tableOfContents; targetAudience; note; subject; classification; relatedItem; identifier; location; accessCondition; ,<a href="mods.part.text.html">part</a>; extension; recordInfo</dd>
  <h2>MODS/relatedItem/part/text</h2>
  <dd><ins><font color="brown">XPath:</font></ins>
	<ul>
		<li>/mods/relatedItem/@displayLabel="Issue"</li>
		<li>/mods/recordInfo/relatedItem/note</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">SOLR:</font></ins>
	<ul>
		<li>mods_part_detail_volume_number_ms</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">IMI Columns: </font></ins>
	<ul>
		<li>bucket</li>
		</ul>
	</dd>
	<p><font color="red"><i>Last Updated: </i></font>11/03/2020</p>
</dl>

</body>
</html>