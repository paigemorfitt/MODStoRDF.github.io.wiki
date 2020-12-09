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
  <dd><ins><font color="brown">Subelements:</font></ins>namePart,nameIdentifier,displayForm,affiliation,role,description,etal
   </dd>
  <dd><ins><font color="brown">XPath</font></ins></dd>
		<ul>
			<li>/mods/name/namePart</li>
		</ul>
  </dd>
  <dd><ins><font color="brown">SOLR</font></ins>
		<ul>
			<li> mods_name_corporate_authority_lcnaf_role_roleTerm_text_authority_marcrelator_ms(string)</li>
			<li> mods_name_corporate_authority_lcnaf_role_roleTerm_text_ms(string)</li>
			<li> mods_name_corporate_cultural_affiliation_displayLabel_ms(string)</li>
			<li> mods_name_corporate_cultural_affiliation_ms(string)</li>
			<li> mods_name_corporate_cultural_affiliation_namePart_ms(string)</li>
			<li> mods_name_corporate_cultural_affiliation_role_roleTerm_ms(string)</li>
			<li> mods_name_corporate_degree_grantor_authority_marcrelator_ms(string)</li>
			<li> mods_name_corporate_degree_grantor_authority_marcrelator_role_roleTerm_text_authority_marcrelator_ms(string)</li>
			<li> mods_name_corporate_degree_grantor_authority_marcrelator_role_roleTerm_text_ms(string)</li>
			<li> mods_name_corporate_role_roleTerm_text_ms(string)</li>
			<li> mods_name_corporate_degree_grantor_ms(string)</li>
			<li> mods_name_corporate_degree_grantor_role_roleTerm_text_authority_marcrelator_ms(string)</li>
			<li> mods_name_corporate_degree_grantor_role_roleTerm_text_ms(string)</li>
			<li> mods_name_corporate_displayLabel_ms(string)</li>
			<li> mods_name_corporate_endowment_displayLabel_ms(string)</li>
			<li> mods_name_corporate_endowment_ms(string)</li>
			<li> mods_name_corporate_endowment_namePart_ms(string)</li>
			<li> mods_name_corporate_endowment_role_roleTerm_ms(string)</li>
			<li> mods_name_corporate_grant_information_displayLabel_ms(string)</li>
			<li> mods_name_corporate_grant_information_ms(string)</li>
			<li> mods_name_corporate_grant_information_namePart_ms(string)</li>
			<li> mods_name_corporate_grant_information_role_roleTerm_ms(string)</li>
			<li> mods_name_corporate_major_department_or_program_displayLabel_ms(string)</li>
			<li> mods_name_corporate_major_department_or_program_ms(string)</li>
			<li> mods_name_corporate_major_department_or_program_namePart_ms(string)</li>
			<li> mods_name_corporate_major_department_or_program_role_roleTerm_ms(string)</li>
			<li> mods_name_corporate_namePart_ms(string)</li>
			<li> mods_name_corporate_research_funding_source_or_ocs_program_displayLabel_ms(string)</li>
			<li> mods_name_corporate_research_funding_source_or_ocs_program_ms(string)</li>
			<li> mods_name_corporate_research_funding_source_or_ocs_program_namePart_ms(string)</li>
			<li> mods_name_corporate_research_funding_source_or_ocs_program_role_roleTerm_ms(string)</li>
			<li> mods_name_corporate_role_roleTerm_ms(string)</li>
			<li> mods_name_corporate_role_roleTerm_text_authority_marcrelator_ms(string)</li>
			<li> mods_name_corporate_sponsor(s)_displayLabel_ms(string)</li>
			<li> mods_name_corporate_sponsor(s)_ms(string)</li>
			<li> mods_name_corporate_sponsor(s)_namePart_ms(string)</li>
			<li> mods_name_corporate_sponsor(s)_role_roleTerm_ms(string)</li>
			<li> mods_name_personal_advisor(s)_displayLabel_ms(string)</li>
			<li> mods_name_personal_advisor(s)_ms(string)</li>
			<li> mods_name_personal_advisor(s)_namePart_ms(string)</li>
			<li> mods_name_personal_advisor(s)_role_roleTerm_ms(string)</li>
			<li> mods_name_personal_affiliation_ms(string)</li>
			<li> mods_name_personal_author_authority_marcrelator_ms(string)</li>
			<li> mods_name_personal_author_authority_marcrelator_role_roleTerm_text_authority_marcrelator_ms(string)</li>
			<li> mods_name_personal_author_authority_marcrelator_role_roleTerm_text_ms(string)</li>
			<li> mods_name_personal_author_ms(string)</li>
			<li> mods_name_personal_author_role_roleTerm_text_authority_marcrelator_ms(string)</li>
			<li> mods_name_personal_author_role_roleTerm_text_ms(string)</li>
			<li> mods_name_personal_committee_member_authority_marcrelator_ms(string)</li>
			<li> mods_name_personal_committee_member_authority_marcrelator_role_roleTerm_text_authority_marcrelator_ms(string)</li>
			<li> mods_name_personal_committee_member_authority_marcrelator_role_roleTerm_text_ms(string)</li>
			<li> mods_name_personal_committee_member_ms(string)</li>
			<li> mods_name_personal_committee_member_role_roleTerm_text_authority_marcrelator_ms(string)</li>
			<li> mods_name_personal_committee_member_role_roleTerm_text_ms(string)</li>
			<li> mods_name_personal_contributor(s)_displayLabel_ms(string)</li>
			<li> mods_name_personal_contributor(s)_ms(string)</li>
			<li> mods_name_personal_contributor(s)_namePart_ms(string)</li>
			<li> mods_name_personal_contributor(s)_role_roleTerm_ms(string)</li>
			<li> mods_name_personal_costume_design_displayLabel_ms(string)</li>
			<li> mods_name_personal_costume_design_ms(string)</li>
			<li> mods_name_personal_costume_design_namePart_ms(string)</li>
			<li> mods_name_personal_costume_design_role_roleTerm_ms(string)</li>
			<li> mods_name_personal_creator(s)_authority_marcrelator_ms(string)</li>
			<li> mods_name_personal_creator(s)_authority_marcrelator_namePart_ms(string)</li>
			<li> mods_name_personal_creator(s)_authority_marcrelator_role_roleTerm_text_authority_marcrelator_ms(string)</li>
			<li> mods_name_personal_creator(s)_authority_marcrelator_role_roleTerm_text_ms(string)</li>
			<li> mods_name_personal_creator(s)_displayForm_ms(string)</li>
			<li> mods_name_personal_creator(s)_displayLabel_ms(string)</li>
			<li> mods_name_personal_creator(s)_ms(string)</li>
			<li> mods_name_personal_creator(s)_namePart_family_ms(string)</li>
			<li> mods_name_personal_creator(s)_namePart_given_ms(string)</li>
			<li> mods_name_personal_creator(s)_namePart_ms(string)</li>
			<li> mods_name_personal_creator(s)_namePart_termsOfAddress_ms(string)</li>
			<li> mods_name_personal_creator(s)_role_roleTerm_ms(string)</li>
			<li> mods_name_personal_creator(s)_role_roleTerm_text_authority_marcrelator_ms(string)</li>
			<li> mods_name_personal_creator(s)_role_roleTerm_text_ms(string)</li>
			<li> mods_name_personal_director_displayLabel_ms(string)</li>
			<li> mods_name_personal_director_ms(string)</li>
			<li> mods_name_personal_director_namePart_ms(string)</li>
			<li> mods_name_personal_director_role_roleTerm_ms(string)</li>
			<li> mods_name_personal_displayForm_ms(string)</li>
			<li> mods_name_personal_displayLabel_ms(string)</li>
			<li> mods_name_personal_donor(s)_displayLabel_ms(string)</li>
			<li> mods_name_personal_donor(s)_ms(string)</li>
			<li> mods_name_personal_donor(s)_namePart_ms(string)</li>
			<li> mods_name_personal_donor(s)_role_roleTerm_ms(string)</li>
			<li> mods_name_personal_editor(s)_authority_marcrelator_ms(string)</li>
			<li> mods_name_personal_editor(s)_authority_marcrelator_namePart_ms(string)</li>
			<li> mods_name_personal_editor(s)_authority_marcrelator_role_roleTerm_text_authority_marcrelator_ms(string)</li>
			<li> mods_name_personal_editor(s)_authority_marcrelator_role_roleTerm_text_ms(string)</li>
			<li> mods_name_personal_editor(s)_ms(string)</li>
			<li> mods_name_personal_editor(s)_namePart_ms(string)</li>
			<li> mods_name_personal_editor(s)_role_roleTerm_text_authority_marcrelator_ms(string)</li>
			<li> mods_name_personal_editor(s)_role_roleTerm_text_ms(string)</li>
			<li> mods_name_personal_lighting_design_displayLabel_ms(string)</li>
			<li> mods_name_personal_lighting_design_ms(string)</li>
			<li> mods_name_personal_lighting_design_namePart_ms(string)</li>
			<li> mods_name_personal_lighting_design_role_roleTerm_ms(string)</li>
			<li> mods_name_personal_namePart_family_ms(string)</li>
			<li> mods_name_personal_namePart_given_ms(string)</li>
			<li> mods_name_personal_namePart_ms(string)</li>
			<li> mods_name_personal_namePart_termsOfAddress_ms(string)</li>
			<li> mods_name_personal_playwright_displayLabel_ms(string)</li>
			<li> mods_name_personal_playwright_ms(string)</li>
			<li> mods_name_personal_playwright_namePart_ms(string)</li>
			<li> mods_name_personal_playwright_role_roleTerm_ms(string)</li>
			<li> mods_name_personal_props_design_displayLabel_ms(string)</li>
			<li> mods_name_personal_props_design_ms(string)</li>
			<li> mods_name_personal_props_design_namePart_ms(string)</li>
			<li> mods_name_personal_props_design_role_roleTerm_ms(string)</li>
			<li> mods_name_personal_role_roleTerm_ms(string)</li>
			<li> mods_name_personal_role_roleTerm_text_authority_marcrelator_ms(string)</li>
			<li> mods_name_personal_role_roleTerm_text_ms(string)</li>
			<li> mods_name_personal_set_design_displayLabel_ms(string)</li>
			<li> mods_name_personal_set_design_ms(string)</li>
			<li> mods_name_personal_set_design_namePart_ms(string)</li>
			<li> mods_name_personal_set_design_role_roleTerm_ms(string)</li>
			<li> mods_name_personal_sound_design_displayLabel_ms(string)</li>
			<li> mods_name_personal_sound_design_ms(string)</li>
			<li> mods_name_personal_sound_design_namePart_ms(string)</li>
			<li> mods_name_personal_sound_design_role_roleTerm_ms(string)</li>
			<li> mods_name_personal_state_manager_displayLabel_ms(string)</li>
			<li> mods_name_personal_state_manager_ms(string)</li>
			<li> mods_name_personal_state_manager_namePart_ms(string)</li>
			<li> mods_name_personal_state_manager_role_roleTerm_ms(string)</li>
			<li> mods_name_personal_tech_director_displayLabel_ms(string)</li>
			<li> mods_name_personal_tech_director_ms(string)</li>
			<li> mods_name_personal_tech_director_namePart_ms(string)</li>
			<li> mods_name_personal_tech_director_role_roleTerm_ms(string)</li>
			<li> mods_name_personal_thesis_advisor_authority_marcrelator_ms(string)</li>
			<li> mods_name_personal_thesis_advisor_authority_marcrelator_role_roleTerm_text_authority_marcrelator_ms(string)</li>
			<li> mods_name_personal_thesis_advisor_authority_marcrelator_role_roleTerm_text_ms(string)</li>
			<li> mods_name_personal_thesis_advisor_ms(string)</li>
			<li> mods_name_personal_thesis_advisor_role_roleTerm_text_authority_marcrelator_ms(string)</li>
			<li> mods_name_personal_thesis_advisor_role_roleTerm_text_ms(string)</li>
			<li> mods_name_corporate_funding_source_displayLabel_ms(string)</li>
			<li> mods_name_corporate_funding_source_ms(string)</li>
			<li> mods_name_corporate_funding_source_namePart_ms(string)</li>
			<li> mods_name_corporate_funding_source_role_roleTerm_ms(string)</li>
	</ul>
  </dd>
  <dd><ins><font color="brown">IMI Columns</font></ins>
	<ul>
		<li>contributors</li>
		<li>bp_categories (defunct)</li>
		<li>advisors</li>
		<li>costume_design(defunct)</li>
		<li>creators</li>
		<li>cultural_affiliation(defunct)</li>
		<li>director(defunct)</li>
		<li>donor(defunct)</li>
		<li>endowment(defunct)</li>
		<li>instructor(defunct)</li>
		<li>lighting_design(defunct)</li>
		<li>department</li>
		<li>playwright(defunct)</li>
		<li>props_design(defunct)</li>
		<li>funding_sources</li>
		<li>research_project(defunct)</li>
		<li>set_design(defunct)</li>
		<li>sound_design(defunct)</li>
		<li>sponsor(defunct)</li>
		<li>stage_manager(defunct)</li>
		<li>tech_director(defunct)</li>
		<li>editor(defunct)</li>
		</ul>
	</dd>
</dl>
<dl>
	<p><font color="red"><i>Last Updated: </i></font>12/9/2020</p>
</dl>

</body>
</html>