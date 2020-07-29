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
  <dd><ins><font color="brown">Definition</font></ins>The name of a person, organization, or event (conference, meeting, etc.) associated in some way with the resource <a href="https://www.loc.gov/standards/mods/userguide/name.html"> (resources)<a/></dd>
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
<li>/mods/name/@displayLabel="Academic Discipline"</li>
<li>/mods/name/@displayLabel="Advisor(s)"</li>
<li>/mods/name/@displayLabel="Contributor(s)"</li>
<li>/mods/name/@displayLabel="Costume Design"</li>
<li>/mods/name/@displayLabel="Creator(s)"</li>
<li>/mods/name/@displayLabel="Cultural Affiliation"</li>
<li>/mods/name/@displayLabel="Director"</li>
<li>/mods/name/@displayLabel="Donor"</li>
<li>/mods/name/@displayLabel="Endowment"</li>
<li>/mods/name/@displayLabel="Instructor(s)"</li>
<li>/mods/name/@displayLabel="Lighting Design"</li>
<li>/mods/name/@displayLabel="Major Department or Program"</li>
<li>/mods/name/@displayLabel="Playwright"</li>
<li>/mods/name/@displayLabel="Props Design"</li>
<li>/mods/name/@displayLabel="Research Source or OCS Program"</li>
<li>/mods/name/@displayLabel="Set Design"</li>
<li>/mods/name/@displayLabel="Sound Design"</li>
<li>/mods/name/@displayLabel="Sponsor(s)"</li>
<li>/mods/name/@displayLabel="Stage Manager"</li>
<li>/mods/name/@displayLabel="Tech Director"</li>
<li>/mods/name/displayForm</li>
<li>/mods/name/namePart</li>
<li>/mods/name/namePart/@type="family"</li>
<li>/mods/name/namePart/@type="given"</li>
<li>/mods/name/namePart/@type="termsOfAddress"</li>
		</ul>
  </dd>
  <dd><ins><font color="brown">SOLR</font></ins>
		<ul>
<li>mods_name_corporate_cultural_affiliation_displayLabel_ms,</li>
<li>mods_name_corporate_cultural_affiliation_ms,</li>
<li>mods_name_corporate_cultural_affiliation_namePart_ms,</li>
<li>mods_name_corporate_cultural_affiliation_role_roleTerm_ms"</li>
<li>mods_name_corporate_endowment_displayLabel_ms</li>
<li>mods_name_corporate_endowment_ms</li>
<li>mods_name_corporate_endowment_namePart_ms</li>
<li>mods_name_corporate_endowment_role_roleTerm_ms"</li>
<li>mods_name_corporate_research_funding_source_or_ocs_program_displayLabel_ms</li>
<li>mods_name_corporate_research_funding_source_or_ocs_program_ms</li>
<li>mods_name_corporate_research_funding_source_or_ocs_program_namePart_ms</li>
<li>mods_name_corporate_research_funding_source_or_ocs_program_role_roleTerm_ms"</li>
<li>mods_name_corporate_role_roleTerm_ms,</li>
<li>mods_name_corporate_role_roleTerm_text_ms"</li>
<li>mods_name_corporate_sponsor(s)_displayLabel_ms</li>
<li>mods_name_corporate_sponsor(s)_ms</li>
<li>mods_name_corporate_sponsor(s)_namePart_ms</li>
<li>mods_name_corporate_sponsor(s)_role_roleTerm_ms"</li>
<li>mods_name_personal_advisor(s)_displayLabel_ms,</li>
<li>mods_name_personal_advisor(s)_ms,</li>
<li>mods_name_personal_advisor(s)_namePart_ms,</li>
<li>mods_name_personal_advisor(s)_role_roleTerm_ms"</li>
<li>mods_name_personal_affiliation_ms</li>
<li>mods_name_personal_contributor(s)_displayLabel_ms,</li>
<li>mods_name_personal_contributor(s)_ms,</li>
<li>mods_name_personal_contributor(s)_namePart_ms,</li>
<li>mods_name_personal_contributor(s)_role_roleTerm_ms"</li>
<li>mods_name_personal_costume_design_displayLabel_ms,</li>
<li>mods_name_personal_costume_design_ms,</li>
<li>mods_name_personal_costume_design_namePart_ms,</li>
<li>mods_name_personal_costume_design_role_roleTerm_ms"</li>
<li>mods_name_personal_creator(s)_displayLabel_ms</li>
<li>mods_name_personal_creator(s)_namePart_family_ms</li>
<li>mods_name_personal_creator(s)_namePart_given_ms</li>
<li>mods_name_personal_creator(s)_namePart_termsOfAddress_ms</li>
<li>mods_name_personal_director_displayLabel_ms</li>
<li>mods_name_personal_director_ms</li>
<li>mods_name_personal_director_namePart_ms</li>
<li>mods_name_personal_director_role_roleTerm_ms"</li>
<li>mods_name_personal_displayForm_ms</li>
<li>mods_name_personal_donor(s)_displayLabel_ms</li>
<li>mods_name_personal_donor(s)_ms</li>
<li>mods_name_personal_donor(s)_namePart_ms</li>
<li>mods_name_personal_donor(s)_role_roleTerm_ms"</li>
<li>mods_name_personal_lighting_design_displayLabel_ms</li>
<li>mods_name_personal_lighting_design_ms</li>
<li>mods_name_personal_lighting_design_namePart_ms</li>
<li>mods_name_personal_lighting_design_role_roleTerm_ms"</li>
<li>mods_name_personal_playwright_displayLabel_ms</li>
<li>mods_name_personal_playwright_ms</li>
<li>mods_name_personal_playwright_namePart_ms</li>
<li>mods_name_personal_playwright_role_roleTerm_ms"</li>
<li>mods_name_personal_props_design_displayLabel_ms</li>
<li>mods_name_personal_props_design_ms</li>
<li>mods_name_personal_props_design_namePart_ms</li>
<li>mods_name_personal_props_design_role_roleTerm_ms"</li>
<li>mods_name_personal_set_design_displayLabel_ms</li>
<li>mods_name_personal_set_design_ms</li>
<li>mods_name_personal_set_design_namePart_ms</li>
<li>mods_name_personal_set_design_role_roleTerm_ms"</li>
<li>mods_name_personal_sound_design_displayLabel_ms</li>
<li>mods_name_personal_sound_design_ms</li>
<li>mods_name_personal_sound_design_namePart_ms</li>
<li>mods_name_personal_sound_design_role_roleTerm_ms"</li>
<li>mods_name_personal_state_manager_displayLabel_ms</li>
<li>mods_name_personal_state_manager_ms</li>
<li>mods_name_personal_state_manager_namePart_ms</li>
<li>mods_name_personal_state_manager_role_roleTerm_ms"</li>
<li>mods_name_personal_tech_director_displayLabel_ms</li>
<li>mods_name_personal_tech_director_ms</li>
<li>mods_name_personal_tech_director_namePart_ms</li>
<li>mods_name_personal_tech_director_role_roleTerm_ms"</li>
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
	<p><font color="red"><i>Last Updated: </i></font>7/29/2020</p>
</dl>

</body>
</html>