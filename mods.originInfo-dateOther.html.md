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

<h1>MODS/originInfo</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition</font></ins>Information about the origin of the resource, including place of origin or publication, publisher/originator, and dates associated with the resource.
</dd>
  <dd><ins><font color="brown">Attributes</font></ins>lang; xml:lang; script; transliteration;altrepGroup;displayLabel;eventType</dd>
  <dd><ins><font color="brown">Subelements:</font></ins> place;publisher;dateIssued;dateCreated;dateCaptured;dateValid;dateModified;copyrightDate;<a href="#dateOther">dateOther</a>;edition;issuance;frequency</dd>
  <dd><ins><font color="brown">XPath</font></ins></dd>
		<li>/mods/originInfo</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">SOLR</font></ins>
		<ul>
			<li>N/A</li>
		</ul>
  </dd>
  
<h2 id="dateOther">MODS/originInfo/dateOther</h2>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition</font></ins>A date that does not fall into another category but is important to record.
</dd>
  <dd><ins><font color="brown">Attributes</font></ins>encoding;point;keyDate;qualifier;calendar;lang;xml:lang;script;transliteration;type</dd>
  <dd><ins><font color="brown">Subelements:</font></ins>N/A</dd>
  <dd><ins><font color="brown">XPath</font></ins></dd>
<li>/mods/originInfo/dateOther</li>
<li>/mods/originInfo/@displayLabel="Display Date";</li>
<li>/mods/originInfo/@displayLabel="OAI Harvester Date";</li>
<li>/mods/originInfo/@displayLabel="Graduation Year";</li>
<li>/mods/originInfo/dateOther/@type="conference_year";</li>
<li>/mods/originInfo/@displayLabel="Broad Date";</li>
<li>/mods/originInfo/@displayLabel="Date Created (circa)";</li>
<li>/mods/originInfo/dateOther/@type="publication_date";</li>
<li>/mods/originInfo/@displayLabel="Broad Date"</li>
<li>
	</ul>
  </dd>
  <dd><ins><font color="brown">SOLR</font></ins>
		<ul>
<li>mods_originInfo_type_mods_display_date_dateOther_ms</li>
<li>mods_originInfo_encoding_edtf_type_graduation_year_dateOther_ms</li>
<li>mods_originInfo_encoding_edtf_type_oai_harvester_date_dateOther_ms</li>
<li>mods_originInfo_encoding_marc_point_end_qualifier_approximate_type_broad_date_dateOther_ms</li>
<li>mods_originInfo_encoding_marc_point_start_qualifier_approximate_type_broad_date_dateOther_ms</li>
<li>mods_originInfo_encoding_marc_point_start_qualifier_questionable_type_broad_date_dateOther_ms</li>
<li>mods_originInfo_encoding_marc_qualifier_approximate_type_broad_date_dateOther_ms</li>
<li>mods_originInfo_encoding_marc_qualifier_approximate_type_date_created_dateOther_ms</li>
<li>mods_originInfo_encoding_marc_qualifier_questionable_type_broad_date_dateOther_ms</li>
<li>mods_originInfo_encoding_marc_type_graduation_year_dateOther_ms</li>
<li>mods_originInfo_point_end_qualifier_approximate_type_broad_date_dateOther_ms</li>
<li>mods_originInfo_point_end_qualifier_approximate_type_date_created_dateOther_ms</li>
<li>mods_originInfo_point_end_type_broad_date_dateOther_ms</li>
<li>mods_originInfo_point_end_type_date_created_dateOther_ms</li>
<li>mods_originInfo_point_start_qualifier_approximate_type_broad_date_dateOther_ms</li>
<li>mods_originInfo_point_start_qualifier_approximate_type_date_created_dateOther_ms</li>
<li>mods_originInfo_point_start_type_broad_date_dateOther_ms</li>
<li>mods_originInfo_point_start_type_date_created_dateOther_ms</li>
<li>mods_originInfo_qualifier_approximate_type_broad_date_dateOther_ms</li>
<li>mods_originInfo_qualifier_approximate_type_date_created_dateOther_ms</li>
<li>mods_originInfo_qualifier_edtf_type_oai_harvester_date_dateOther_ms</li>
<li>mods_originInfo_type_oai_harvester_date_dateOther_ms</li>
<li>"mods_originInfo_encoding_edtf_type_conference_year_dateOther_dt: mods_originInfo_encoding_edtf_type_conference_year_dateOther_dt(date)
mods_originInfo_encoding_edtf_type_conference_year_dateOther_mdt: mods_originInfo_encoding_edtf_type_conference_year_dateOther_mdt(date)
mods_originInfo_encoding_edtf_type_conference_year_dateOther_mlt: mods_originInfo_encoding_edtf_type_conference_year_dateOther_mlt(mappedLowerText)
mods_originInfo_encoding_edtf_type_conference_year_dateOther_ms: mods_originInfo_encoding_edtf_type_conference_year_dateOther_ms(string)
mods_originInfo_encoding_edtf_type_conference_year_dateOther_mt: mods_originInfo_encoding_edtf_type_conference_year_dateOther_mt(text)
mods_originInfo_encoding_edtf_type_conference_year_dateOther_s: mods_originInfo_encoding_edtf_type_conference_year_dateOther_s(string)
mods_originInfo_encoding_edtf_type_conference_year_dateOther_ss: mods_originInfo_encoding_edtf_type_conference_year_dateOther_ss(moreSortableString)
mods_originInfo_encoding_edtf_type_conference_year_dateOther_t: mods_originInfo_encoding_edtf_type_conference_year_dateOther_t(text)"</li>
		</ul>
  </dd> 
  <dd><ins><font color="brown">IMI Columns</font></ins>
	<ul>
		<li>mods_display_date</li>
		<li>oai_harvester_date</li>
		<li>graduation_year</li>
		<li>conference_year</li>
		<li>broad_date</li>
		<li>broad_creation_date</li>
		<li>date_created</li>
		<li>publication_date</li>
		<li>broad_date</li>
		</ul>
	</dd>
</dl>
<dl>
	<p><font color="red"><i>Last Updated: </i></font>7/24/2020</p>
</dl>

</body>
</html>