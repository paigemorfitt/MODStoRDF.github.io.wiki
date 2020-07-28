<!DOCTYPE html>
<html>

<body>

</head>
<body>
<table style="width:100%">
  <tr>
    <th><a href="index.html">Main page</a></th>
	<th><a href="IMI.html">IMI Columns</a></th>
    <th>MODS Fields</th>
    <th><a href="RDF.html">RDF Fields</a></th>
  </tr>
</table>

<h1>IMI Columns</h1
<p><id="top">MODS Rules</id></p>
<table>
    <tr>
        <th><a href="#abstract">abstract</a></th>
        <th><a href="#accessCondition">accessCondition</a></th>
        <th>genre</th>
        <th><a href="#identifier">identifier</a></th>
   </tr>
   <tr>
		<th>language</th>
		<th>location</th>
		<th>name</th>
		<th>note</th>
   </tr>
   <tr>
		<th><a href="#originInfo">originInfo</a></th>
		<th>part</th>
		<th>place</th>
		<th>physicalDescription</th>
   </tr>
   <tr>
		<th>recordInfo</th>
		<th>relatedItem</th>
		<th>subject</th>
		<th>title</th>
	</tr>
	<tr>
		<th>typeOfResource</th>
	</tr>

</table>
<table style="width:100%">
<h1><id="abstract">abstract</id></h1>
	<tr>
		<th>Definition</th>
		<th>A summary of the content of the resource</th>
	</tr>
	<tr>
		<th>Attributes</th>
		<th> type; displayLabel; shareable; altRepGroup; altFormat; contentType; xlink; lang; xml:lang; script; transliteration</th>
	</tr>
	<tr>
		<th>Subelements</th>
		<th>N/A</th>
	</tr>
	<tr>
		<th>XPath</th>
		<th>
             <ul>
                <li>/mods/abstract/@displayLabel="Abstract"</li>
                <li>/mods/abstract/@displayLabel="Description"</li>
                <li>/mods/abstract</li>
            </ul>
		</th>
	</tr>
	<tr>
		<th>SOLR</th>
		<th>
            <ul>
				<li>mods_abstract_ms</li>
                <li>mods_abstract_displayLabel_ms</li>
                <li>mods_abstract_html_displayLabel_ms</li>
            </ul>
        </th>
	</tr>
	<tr>
		<th>IMI Colum</th>
		<th>
            <ul>
				<li>abstract[abstract]</li>
                <li>abstract[description]</li>
                <li>image_captain</li>
				<li>production_info</li>
            </ul>
        </th>
	</tr>
</table>
<p><a href="#top">top</a></p>

<table style="width:100%">
<h1><id="accessCondition">accessCondition</id></h1>
	<tr>
		<th>Definition</th>
		<th>Information about restrictions imposed on access to a resource.</th>
	</tr>
	<tr>
		<th>Attributes</th>
		<th> type; displayLabel; altRepGroup; altFormat; contentType; xlink; lang; xml:lang; script; transliteration</th>
	</tr>
	<tr>
		<th>Subelements</th>
		<th>N/A</th>
	</tr>
	<tr>
		<th>XPath</th>
		<th>
             <ul>
                <li>mods/accessCondition/@type="Access Statement"</li>
                <li>/mods/accessCondition</li>
            </ul>
		</th>
	</tr>
	<tr>
		<th>SOLR</th>
		<th>
            <ul>
				<li>mods_accessCondition_ms</li>
                <li>mods_accessCondition_displayLabel_ms</li>
                <li>mods_accessCondition_Access_Statement_ms</li>
            </ul>
        </th>
	</tr>
	<tr>
		<th>IMI Colum</th>
		<th>
            <ul>
				<li>access_condition</li>
                <li>copyright_notes</li>
                <li>image_captain</li>
				<li>create_openurl</li>
				<li>distribution_license</li>
				<li>rights</li>
				<li>rights_statement</li>
				<li>state</li>
				<li>terms_of_use</li>
            </ul>
        </th>
	</tr>
</table>
<p><a href="#top">top</a></p>
<p>Updated:7/14/2020</p>
<table style="width:100%">
<h1><id="identifier">identifier</id></h1>
	<tr>
		<th>Definition</th>
		<th>Contains a unique standard number or code that distinctively identifies a resource.
	<tr>
		<th>Attributes</th>
		<th>lang; xml:lang;script; transliteration; altRepGroup; displayLabel; typeURI; type; invalid</th>
	</tr>
	<tr>
		<th>Subelements</th>
		<th>N/A</th>
	</tr>
	<tr>
		<th>XPath</th>
		<th>
			<ul>
				<li>/mods/identifier/@displayLabel="Accession Number"</li>
				<li>/mods/identifier/@displayLabel="Local Handle"</li>
				<li>/mods/identifier/@displayLabel="Maxey Catalog Number"</li>
				<li>/mods/identifier/@displayLabel="Old Catalog Number"</li>
				<li>/mods/identifier/@displayLabel="Permanent URL"</li>
				<li>/mods/identifier/@displayLabel="Recommended Citation"</li>
			</ul>
		</th>
	</tr>
	<tr>
		<th>SOLR</th>
		<th>
			<ul>
				<li>mods_identifier_uri_displayLabel_ms</li>
				<li>mods_identifier_uri_ms</li>
				<li>mods_identifier_local_ms</li>
				<li>mods_identifier_local_displayLabel_ms</li>
				<li>mods_identifier_uri_ms</li>
				<li>mods_identifier_uri_displayLabel_ms</li>
			</ul>
        </th>
	</tr>
	<tr>
		<th>IMI Colum</th>
		<th>
			<ul>
				<li>accession_number</li>
				<li>local_handel</li>
				<li>catalog_id</li>
				<li>old_cat_id</li>
				<li>permanent_url</li>
				<li>custom_citation</li>
				<li>recommended_citation</li>
			</ul>
        </th>
	</tr>
</table>
<p><a href="#top">top</a></p>
<p>Updated:7/28/2020</p>
</body>
</html>