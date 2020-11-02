<!DOCTYPE html>
<html>

<body>
<table style="width:100%">
  <tr>
    <th><a href="index.html">Main page</a></th>
	<th><a href="IMI.html">IMI Columns</a></th>
    <th><a href="MODS.html">MODS Fields</a></th>
    <th><a href="RDF.html">RDF Fields</a></th>
  </tr>
</table>

<h1>Migration Questions</h1>

<dt>
	<li>IMI/abstract : Is this going to be one field or two? currently, this field is being used as an Abstrace field, and a Description field based on different collections. Will this need to be broken up into two different fields for RDF mapping, or can we use different YAML files for different collections?  </li>
	<p><i>Question date: </i>10/02/2020</p>
        <li>Answer: it is easier to break into two fields. Otherwise a code would be needed</li>
</dt>
<dt>
	<li>IMI/embargo_date : How do we store this information upon migration? How do we display a field that displays only for items under embargo, and remove once the embargo is expired?</li>
	<p><i>Question date: </i>10/02/2020</p>
</dt>
</body>
</html>