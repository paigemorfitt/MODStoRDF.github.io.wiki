<!DOCTYPE html>
<html>
<head>

</head>
<body>

<table style="width:100%">
  <tr>
    <th>Main page</th>
	<th><a href="IMI.html">IMI Columns</a></th>
    <th><a href="MODS.html">MODS Fields</a></th>
    <th><a href="RDF.html">RDF Fields</a></th>
  </tr>
<table>

 <h1>Arminda information page</h1> 
  
<p>Collections in Arminda..</p>
   <tr>
    <th><a href="Archives.html">Archives</a></th>
	<th><a href="Theses.html">Theses</a></th>
    <th><a href="Scholarship.html">Scholarship</a></th>
    <th><a href="Offices&Programs.html">Offices & Programs</a></th>
	<th><a href="Newspapers.html">Newspapers</a></th>
  </tr>
 </table>
  
</table>
<p>This is an explination of metadata that is in Arminda, Islandora repository for Whitman College; moving from IMI to MODS to RDF. Below are the fields moving from IMI to MODS to RDF, fields that have been through the review process. See link for  <a href="IMItoMODS.html">IMI to MODS</a> or <a href="IMItoRDF.html">IMI to RDF</a> (both untested).</p> 
<p>See <a href="migration questions.html">Migration Questions</a> for fields that are "under review".</p>
<table>
  <tr>
    <th>IMI Column</th>
    <th>MODS field</th>
    <th>RDF field</th>
	<th>Comments</th>
  </tr>
  <tr>
    <td><a href="abstract.html">abstract</a></td>
    <td><a href="mods.abstract.html">abstract</a></td>
    <td><a href="rdf.abstract">dc:abstract </a></td>
	<td>contains html</td>
  </tr>
   <tr>
    <td><a href="access_condition.html">access_condition</a></td>
    <td><a href="mods.access_condition.html">accessCondition</a></td>
    <td><a href="rdf.rdau.p60496.html">rdau:P60496</a></td>
	<td></td>
  </tr>
   <tr>
    <td><a href="IMI.advisor.html">advisors</a></td>
    <td><a href="mods.name.html">name/namePart</a></td>
    <td><a href="rdf.relators-ths.html">foaf:name / relators:ths</a></td>
	<td>is repeatable</td>
  </tr>
   <tr>
    <td><a href="box.html">box</a></td>
    <td>N/A</td>
    <td>N/A</td>
	<td></td>
  </tr>
  <tr>
    <td><a href="bucket.html">bucket</a></td>
    <td><a href="relateditem_note.html">relatedItem/note</a></td>
    <td>N/A</td>
	<td></td>
  </tr>
  <tr>
    <td><a href="campus_location.html">campus_location</a></td>
    <td><a href="mods.location-physicalLocation.html">N/A</a></td>
    <td><a href="rdf.contentLocation.html">N/A</a></td>
	<td></td>
  </tr>
  <tr>
    <td><a href="city.html">city</a></td>
    <td><a href="mods.originInfo-place-placeTerm.html">originInfo/place/placeTerm</a></td>
    <td><a href="rdf.locationCreation.html">schema:locationCreated</a></td>
	<td></td>
  </tr>
   <tr>
    <td><a href="authors.html">creators</a></td>
    <td><a href="mods.name.html">name/namePart</a></td>
    <td><a href="rdf.relators-aut.html">foaf:name / relators:aut</a></td>
	<td>is repeatable</td>
  </tr>
  <tr>
    <td><a href="cmodel.html">cmodel</a></td>
    <td>N/A</td>
    <td>N/A</td>
	<td></td>
  </tr>
  <tr>
    <td><a href="contributors.html">contributors</a></td>
    <td><a href="mods.name.html">name/namePart</a></td>
    <td><a href="rdf.relators-ctb.html">foaf:name / relators:ctb</a></td>
	<td>is repeatable</td>
  </tr>
  <tr>
    <td><a href="coverage_spatial.html">coverage_spatial</a></td>
    <td><a href="mods.subject-geographic.html">subject/geographic</a></td>
    <td><a href="rdf.spatial.html">dc:spatial</a></td>
	<td>is repeatable</td>
  </tr>
    <tr>
    <td><a href="mods_display_date.html">date_display</a></td>
    <td><a href="mods.originInfo-dateOther.html">originInfo/dateOther</a></td>
    <td><a href="rdf.date.html">dc:date</a></td>
	<td></td>
  </tr>
   <tr>
    <td><a href="oai_harvester_date.html">date_encoded</a></td>
    <td><a href="mods.originInfo-dateOther.html">originInfo/dateOther</a></td>
    <td><a href="rdf.p60324.html">rdau:P60324</a></td>
	<td></td>
  </tr>  
   <tr>
    <td><a href="date-issued.html">date_issued</a></td>
    <td><a href="mods.originInfo-dateIssued.html">originInfo/dateIssued</a></td>
    <td><a href="rdf.valid.html">dc:valid</a></td>
	<td></td>
  </tr>
  <tr>
    <td><a href="mods_date_created_keydate.html">date_sort</a></td>
    <td><a href="mods.originInfo-dateCreated.html">originInfo/dateCreated</a></td>
    <td><a href="rdf.created.html">dc:created</a></td>
	<td></td>
  </tr>
  <tr>
    <td><a href="department.html">department</a></td>
    <td><a href="mods.name.html">name/namePart</a></td>
    <td><a href="RDF.department.html">schema:department</a></td>
	<td>is repeatable</td>
  </tr>
  <tr>
    <td><a href="description.html">description</a></td>
    <td><a href="mods.name.html">name/namePart</a></td>
    <td><a href="RDF.description.html">dc:description</a></td>
	<td>contains html</td>
  </tr>
  <tr>
    <td><a href="embargo_date.html">embargo_date</a></td>
    <td><a href="mods.originInfo-dateValid.html">originInfo/dateValid</a></td>
    <td><a href="rdf.availabilityStarts.html">schema:avalibilityStarts</a></td>
	<td></td>
  </tr>
  <tr>
    <td><a href="extent.html">extent**</a></td>
    <td><a href="mods.physicalDescription-extent.html">physicalDescription/extent</a></td>
    <td><a href="rdf.extent.html">dc:extent</a></td>
	<td></td>
  </tr>
    <tr>
    <td><a href="filepath.html">filepath**</a></td>
    <td><a href="mods.identifier.html">identifier</a></td>
    <td><a href="RDF.rdau.p40077.html">rdau:P40077</a></td>
	<td></td>
  </tr>
    <tr>
    <td><a href="funding_source.html">funding_sources</a></td>
    <td><a href="mods.name.html">name/namePart</a></td>
    <td><a href="RDF.relators-spn.html">foaf:name / relators:spn</a></td>
	<td></td>
  </tr>
  <tr>
    <td><a href="genre.html">genre**</a></td>
    <td><a href="mods.genre.html">genre</a></td>
    <td><a href="rdf.genre.html">schema:genre</a></td>
	<td>is repeatable</td>
  </tr>
     <tr>
    <td><a href="context_key.html">identifier_unique</a></td>
    <td><a href="MODS.identifier.html">identifier</a></td>
    <td><a href="RDF.identifier.html">dc:identifier</a></td>
	<td></td>
  </tr>
  <tr>
    <td><a href="part.issue.html">issue</a></td>
    <td><a href="mods.part-detail-number.html">part/detail/number</a></td>
    <td><a href="RDF.isPartOf.html">dc:isPartOf</a></td>
	<td></td>
  </tr>
  <tr>
    <td><a href="item_identifier.html">item_identifier</a></td>
    <td><a href="MODS.identifier.html">identifier</a></td>
    <td><a href="RDF.schema.identifier.html">schema:identifier</a></td>
	<td></td>
  </tr>
   <tr>
    <td><a href="language.html">language</a></td>
    <td><a href="mods.language.languageTerm.html">language/languageTerm</a></td>
    <td><a href="rdf.language.html">dc:language</a></td>
	<td>is repeatable</td>
  </tr>
  <tr>
    <td><a href="license_file.html">license_file</a></td>
    <td>N/A</td>
    <td>N/A</td>
	<td></td>
  </tr>
  <tr>
    <td><a href="line_num.html">line_num</a>(under construction)</td>
    <td>N/A</td>
    <td>N/A</td>
	<td></td>
  </tr>
   <tr>
    <td><a href="obj_file.html">OBJ</a></td>
    <td>N/A</td>
    <td>N/A</td>
	<td></td>
  </tr> 
   <tr>
    <td><a href="obj_file.html">obj_file</a></td>
    <td>N/A</td>
    <td>N/A</td>
	<td></td>
  </tr>  
   <tr>
    <td><a href="origin.html">origin</a></td>
    <td><a href="mods.originInfo-place-placeTerm.html">originInfo/place/placeTerm</a></td>
    <td><a href="rdf.p60523.html">rdau:P60523</a></td>
	<td>is repeatable</td>
  </tr>
  <tr>
    <td><a href="pages.html">pages</a></td>
    <td><a href="mods.part-extent-total.html">part/extent/total</a></td>
    <td><a href="rdau.p60550.html">rdau:P60550</a></td>
	<td></td>
  </tr>
  <tr>
    <td><a href="parent.html">parent</a></td>
    <td>N/A</td>
    <td>N/A</td>
	<td></td>
  </tr>
   <tr>
    <td><a href="permanent_url.html">permanent_url</a></td>
    <td><a href="MODS.identifier.html">identifier</a></td>
    <td><a href="rdf.p60919.html">rdau:P60919</a></td>
	<td></td>
  </tr>
  <tr>
    <td><a href="pid.html">PID</a></td>
    <td>N/A</td>
    <td>N/A</td>
	<td></td>
  </tr>
   <tr>
    <td><a href="provenance.html">provenance</a></td>
    <td><a href="mods.note.html">note</a></td>
    <td><a href="">dc:provenance</a></td>
	<td></td>
  <tr>
    <td><a href="publication_date.html">publication_date</a></td>
    <td>(under construction)</td>
    <td>(under construction)</td>
	<td></td>
  </tr>
   <tr>
    <td><a href="publisher.html">publisher</a></td>
    <td><a href="mods.originInfo-publisher.html">originInfo/publisher</a></td>
    <td><a href="RDF.relators-pbl.html">foaf:name / relators:pbl</a></td>
	<td>is repeatable</td>
  </tr> 
   <tr>
    <td><a href="rights.html">rights_contact</a></td>
    <td><a href="mods.access_condition.html">accessCondition</a></td>
    <td><a href="rdf.accessibilityControl.html">schema:accessibilityControl</a></td>
	<td>contains html</td>
  </tr>
    <td><a href="rights_statement.html">rights_statement</a></td>
    <td><a href="mods.access_condition.html">accessCondition</a></td>
    <td><a href="rdf.rights.html">dc:rights</a></td>
	<td></td>
  </tr>
  <tr>
    <td><a href="rowNumber.html">rowNumber</a></td>
    <td>N/A</td>
    <td>N/A</td>
	<td></td>
  </tr>
  <tr>
    <td><a href="seq_number.html">seq_number</a></td>
    <td>N/A</td>
    <td>N/A</td>
	<td></td>
  </tr>
  <tr>
    <td><a href="source.html">source</a></td>
    <td><a href="mods.relatedItem.html">relatedItem/part/text</a></td>
    <td><a href="rdf.dc-source.html">dc:source</a></td>
	<td></td>
  </tr>
    <tr>
    <td><a href="keywords.html">subject_keywords</a></td>
    <td><a href="mods.subject.topic.html">subject/topic</a></td>
    <td><a href="rdf.subject.html">dc:subject</a></td>
	<td>is repeatable</td>
  </tr>
  <tr>
    <td><a href="title.html">title</a></td>
    <td><a href="mods.titleInfo.title.html">titleInfo/title</a></td>
    <td><a href="rdf.title.html">dc:title</a></td>
	<td>contains html</td>
  </tr>
    <tr>
    <td><a href="nonenglish_title.html">title_alternative</a></td>
    <td><a href="mods.titleInfo.title.html">titleInfo/title</a></td>
    <td><a href="rdf.alternative.html">dc:alternative</a></td>
	<td>contains html, is repeatable</td>
  </tr>
  <tr>
    <td><a href="download_url.html">url_external</a></td>
    <td><a href="mods.location-url.html">location/url</a></td>
    <td><a href="RDF.url.html">schema:url</a></td>
	<td></td>
  </tr>
  <tr>
    <td><a href="volume.html">volume</a></td>
    <td><a href="mods.part-detail-number.html">part/detail/number</a></td>
    <td><a href="rdf.volumeNumber.html">schema:volumeNumber</a></td>
	<td></td>
  </tr>
  <tr>
    <td><a href="work_type.html">work_type</a></td>
    <td><a href="mods.typeOfResource.html">typeOfResource</a></td>
    <td><a href="rdf.type.html">dc:type</a></td>
	<td>is repeatable</td>
  </tr>
  <tr>
    <td><a href="conference_year.html">year_conference</a></td>
    <td><a href="mods.originInfo-dateOther.html">originInfo/dateOther</a></td>
    <td><a href="rdf.rdau.p60526.html">rdau:P60526</a></td>
	<td></td>
  </tr>
  <tr>
    <td><a href="graduation_year.html">year_graduation</a></td>
    <td><a href="mods.originInfo-dateOther.html">originInfo/dateOther</a></td>
    <td><a href="rdf.rdau.p60514.html">rdau:P60514</td>
	<td></td>
  </tr>
  <tr>
    <td>[MODS/RecordSeries]</td>
    <td><a href="mods.relatedItem.html">relatedItem/part/text</a></td>
    <td><a href="rdf.rdau.p60101.html">rdau:P60101</a></td>
	<td></td>
  </tr>
  <tr>
    <td>[MODS/RecordSeriesID]</td>
    <td>location/holdingSimple/copyInformation</td>
    <td><a href="rdf.rdau.P60348.html">rdau:P60348</a></td>
	<td></td>
  </tr>
  <tr>
    <td>N/A</td>
    <td>MODS/@authority="marccounty"</td>
    <td><a href="">rdau:P60163</a></td>
	<td></td>
  </tr>
  <tr>
    <td>N/A</td>
    <td>MODS/relatedItem/@type="succeeding"/originInfo/issuance</td>
    <td>rdau:P30051</td>
	<td></td>
  </tr>
  <tr>
    <td>N/A</td>
    <td>MODS/relatedItem/@type="succeeding"/originInfo/dateIssued/@point="start"</td>
    <td>schema:startDate</td>
	<td></td>
  </tr>
  <tr>
    <td>N/A</td>
    <td>MODS/relatedItem/@type="succeeding"/originInfo/dateIssued/@point="end"</td>
    <td>schema:endDate</td>
	<td></td>
  </tr>
  <tr>
    <td>N/A</td>
    <td>MODS/relatedItem/@type="succeeding"/originInfo/frequency</td>
    <td><a href="rdf.p60583.html">rdau:P60583</a></td>
	<td></td>
  </tr>
  <tr>
    <td>N/A</td>
    <td>MODS/originInfo/issuance</td>
    <td>rdau;P60049</td>
	<td></td>
  </tr>
  <tr>
    <td>N/A</td>
    <td>MODS/Publication Date/point="start"</td>
    <td>rdau:P60998</td>
	<td></td>
  </tr>
  <tr>
    <td>N/A</td>
    <td>MODS/Publication Date/point="end"</td>
    <td>rdau:61000</td>
	<td></td>
  </tr>
</table>
<p>** New column</p>
<dl>
	<p><font color="red"><i>Last Updated: </i></font>12/9/2020</p>
</dl>
</body>
</html>