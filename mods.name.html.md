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

<h1>MODS/name</h1>
<dl>
  <dt><b>Description</b></dt>
  <dd><ins><font color="brown">Definition</font></ins>The name of a person, organization, or event (conference, meeting, etc.) associated in some way with the resource.</dd>
  <dd><ins><font color="brown">Attributes</font></ins> type; authority; authorityURI; valueURI; usage; displayLabel; nameTitleGroup; altRepGroup; xlink; ID; lang; xml:lang; script; transliteration; etal</dd>
  <dd><ins><font color="brown">Subelements:</font></ins>
		<li>namePart</li>
		<li>nameIdentifier</li>
		<li>displayForm</li>
		<li>affiliation</li>
		<li>role</li>
		<li>description</li>
		<li>etal</li>
   </dd>
  <dd><ins><font color="brown">XPath</font></ins></dd>
		<ul>
			<li>/mods/name/displayForm
/mods/name/namePart/@type="given"
/mods/name/namePart/@type="family"
/mods/name/namePart/@type="given"
/mods/name/namePart/@type="termsOfAddress"
/mods/name/namePart/@type="given"
/mods/name/namePart/@type="family"
/mods/name/namePart/@type="given"
/mods/name/namePart/@type="termsOfAddress"
/mods/name/namePart/@type="given"
/mods/name/namePart/@type="family"
/mods/name/namePart/@type="given"
/mods/name/namePart/@type="termsOfAddress"
N/A-- new field
/mods/name/@displayLabel="Instructor(s)"
/mods/name/@displayLabel="Sponsor(s)"
/mods/name/@displayLabel="Advisor(s)"
/mods/name/@displayLabel="Creator(s)"
/mods/name/@displayLabel="Academic Discipline"
/mods/name/@displayLabel="Contributor(s)"
/mods/name/@displayLabel="Costume Design"
/mods/name/@displayLabel="Cultural Affiliation"
/mods/name/@displayLabel="Major Department or Program"
/mods/name/@displayLabel="Director"
/mods/name/@displayLabel="Donor"
/mods/name/@displayLabel="Endowment"
/mods/name/@displayLabel="Research Source or OCS Program"
/mods/name/@displayLabel="Lighting Design"
/mods/name/@displayLabel="Playwright"
/mods/name/@displayLabel="Props Design"
/mods/name/@displayLabel="Research Source or OCS Program"
/mods/name/@displayLabel="Set Design"
/mods/name/@displayLabel="Sound Design"
/mods/name/@displayLabel="Stage Manager"
/mods/name/@displayLabel="Tech Director"
/mods/name/@displayLabel="Creator(s)"</li>
	<li>/mods/name/namePart</li>
		</ul>
  </dd>
  <dd><ins><font color="brown">SOLR</font></ins>
		<ul>
		<li>mods_name_personal_displayForm_ms</li>
		<li>mods_name_personal_creator(s)_namePart_family_ms</li>
		<li>mods_name_personal_creator(s)_namePart_given_ms</li>
		<li>mods_name_personal_creator(s)_namePart_termsOfAddress_ms</li>
		<li>mods_name_personal_affiliation_ms</li>
		<li>"mods_name_corporate_sponsor(s)_displayLabel_ms</li>
		<li>mods_name_corporate_sponsor(s)_ms</li>
		<li>mods_name_corporate_sponsor(s)_namePart_ms</li>
		<li>mods_name_corporate_sponsor(s)_role_roleTerm_ms"</li>
		<li>"mods_name_personal_advisor(s)_displayLabel_ms,
mods_name_personal_advisor(s)_ms,
mods_name_personal_advisor(s)_namePart_ms,
mods_name_personal_advisor(s)_role_roleTerm_ms"</li>
		<li>mods_name_personal_creator(s)_displayLabel_ms</li>
		<li>"mods_name_corporate_role_roleTerm_ms,
mods_name_corporate_role_roleTerm_text_ms"</li>
		<li>"mods_name_personal_contributor(s)_displayLabel_ms,
mods_name_personal_contributor(s)_ms,
mods_name_personal_contributor(s)_namePart_ms,
mods_name_personal_contributor(s)_role_roleTerm_ms"</li>
		<li>"mods_name_personal_costume_design_displayLabel_ms,
mods_name_personal_costume_design_ms,
mods_name_personal_costume_design_namePart_ms,
mods_name_personal_costume_design_role_roleTerm_ms"</li>
		<li>"mods_name_corporate_cultural_affiliation_displayLabel_ms,
mods_name_corporate_cultural_affiliation_ms,
mods_name_corporate_cultural_affiliation_namePart_ms,
mods_name_corporate_cultural_affiliation_role_roleTerm_ms"</li>
		<li>"mods_name_personal_director_displayLabel_ms
mods_name_personal_director_ms
mods_name_personal_director_namePart_ms
mods_name_personal_director_role_roleTerm_ms"</li>
		<li>"mods_name_personal_donor(s)_displayLabel_ms
mods_name_personal_donor(s)_ms
mods_name_personal_donor(s)_namePart_ms
mods_name_personal_donor(s)_role_roleTerm_ms"</li>
		<li>"mods_name_corporate_endowment_displayLabel_ms
mods_name_corporate_endowment_ms
mods_name_corporate_endowment_namePart_ms
mods_name_corporate_endowment_role_roleTerm_ms"<li>
		<li>"mods_name_corporate_research_funding_source_or_ocs_program_displayLabel_ms
mods_name_corporate_research_funding_source_or_ocs_program_ms
mods_name_corporate_research_funding_source_or_ocs_program_namePart_ms
mods_name_corporate_research_funding_source_or_ocs_program_role_roleTerm_ms"</li>
		<li>"mods_name_personal_lighting_design_displayLabel_ms
mods_name_personal_lighting_design_ms
mods_name_personal_lighting_design_namePart_ms
mods_name_personal_lighting_design_role_roleTerm_ms"</li>
		<li>"mods_name_personal_playwright_displayLabel_ms
mods_name_personal_playwright_ms
mods_name_personal_playwright_namePart_ms
mods_name_personal_playwright_role_roleTerm_ms"</li>
		<li>"mods_name_personal_props_design_displayLabel_ms
mods_name_personal_props_design_ms
mods_name_personal_props_design_namePart_ms
mods_name_personal_props_design_role_roleTerm_ms"</li>
		<li>"mods_name_corporate_research_funding_source_or_ocs_program_displayLabel_ms
mods_name_corporate_research_funding_source_or_ocs_program_ms
mods_name_corporate_research_funding_source_or_ocs_program_namePart_ms
mods_name_corporate_research_funding_source_or_ocs_program_role_roleTerm_ms"</li>
		<li>"mods_name_personal_set_design_displayLabel_ms
mods_name_personal_set_design_ms
mods_name_personal_set_design_namePart_ms
mods_name_personal_set_design_role_roleTerm_ms"</li>
		<li>"mods_name_personal_sound_design_displayLabel_ms
mods_name_personal_sound_design_ms
mods_name_personal_sound_design_namePart_ms
mods_name_personal_sound_design_role_roleTerm_ms"</li>
		<li>"mods_name_personal_state_manager_displayLabel_ms
mods_name_personal_state_manager_ms
mods_name_personal_state_manager_namePart_ms
mods_name_personal_state_manager_role_roleTerm_ms"</li>
		<li>"mods_name_personal_tech_director_displayLabel_ms
mods_name_personal_tech_director_ms
mods_name_personal_tech_director_namePart_ms
mods_name_personal_tech_director_role_roleTerm_ms"</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">IMI Columns</font></ins>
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
	</dd>
</dl>
<dl>
	<p><font color="red"><i>Last Updated: </i></font>7/17/2020</p>
</dl>

</body>
</html>