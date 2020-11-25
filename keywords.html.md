<!DOCTYPE html>
<html>

<body>
<table style="width:100%">
  <tr>
    <th><a href="index.html">Main page</a></th>
	<th><a href="IMI.html">IMI Columns</a></th>
    <th><a href="MODS.html">MODS Fields</a></th>
    <th><a href="#">RDF Fields</a></th>
  </tr>
  <table>
<h1>subject_keywords</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">ARMINDA Use:</font></ins>Term(s) representing the primary topic(s) on which a work is focused</dd>
  <dd><ins><font color="brown">Obligation:</font></ins> Recommended</dd>
  <dd><ins><font color="brown">Repeatable:</font></ins> Yes</dd>
  <dd><ins><font color="brown">Public Field:</font></ins>Yes</dd>
  <dd><ins><font color="brown">Syntax/Formatting:</font></ins>
	<ul>
		<li>Free-text</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">Recommended Controlled Vocabulary:</font></ins>
  		<li>Library of Congress Subject Headings (LCSH)</li>
		<li>Medical Subejct Headings (MeSH)</li>
		<li>Whitman College localized Subject list</li>
  </dd>
  <dd><ins><font color="brown">Notes: </font></ins>
	<ul>
		<li>Field will be used within bounds of staff ability/size of collection</li>
		<li>Contains content from fromer fields:  IMI/lc_subject, IMI/coverage_spatial, and IMI/subject_area. </li>
		<li>Contains HTML, accents, and special characters</li>
		<li>Subject headings will be input into IMI Spreadsheet with no space between separating symbol (either comma or semicolon)</li>
		</ul>
	</dd>
  <dd><font color="blue"><i>Field Changes: </i></font>Previous name: keywords</dd>
</dl>
<dl>
    <dt><b>XPath</b></dt>
	  <dd> <ins><font color="brown">MODS XPath </font></ins> /mods/subject/@displayLabel="Subject Headings"</dd>
		<dd> <ins><font color="brown">RDF XPath</font></ins>/rdf:RDF/rdf:Description/dc:subject</dd>
</dl>
<dl>
	<dt>IMI to MODS</dt>
		<dd>&lt;subject displayLabel="Subject Headings"&gt; 
&lt;topic&gt;{{jsonize(cells["keywords"].value).replace('null', '')}} 
&lt;/topic&gt;&lt;topic authority="lcsh"&gt;{{jsonize(cells["subject_keywords"].value).replace('null', '')}} 
&lt;/topic&gt;&lt;/subject&gt; </dd>
</dl>
<dl>
	<dt>IMI to RDF</dt>
		<dd>&lt;dc:subject&gt;{{jsonize(cells["subject_keywords"].value).replace('null', '')}}&lt;/dc:subject&gt;</dd>
</dl>
</dl>
	<p><font color="red"><i>Last Updated: </i></font>11/25/2020</p>
</dl>

</body>
</html>