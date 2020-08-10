<?xml version="1.0" encoding="UTF-8"?>
<mods xmlns="http://www.loc.gov/mods/v3" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:mods="http://www.loc.gov/mods/v3"
	xsi:schemaLocation="http://www.loc.gov/mods/v3 http://www.loc.gov/standards/mods/v3/mods-3-4.xsd">
	
	<abstract displayLabel="Abstract" type="html">	{{jsonize(cells["abstract"].value).replace('null', '')}}</abstract>
	<abstract displayLabel="Image Caption">{{jsonize(cells["image_caption"].value).replace('null', '')}}</abstract>
	<abstract displayLabel="Production Info">{{jsonize(cells["production_info"].value).replace('null', '')}}</abstract>
	<abstract displayLabel="Image Caption">{{jsonize(cells["image_source"].value).replace('null', '')}}</abstract>
	
	
	<accessCondition type="Access Statement">{{jsonize(cells["access_condition"].value).replace('null', '')}}</accessCondition>
	<accessCondition displayLabel="Rights">{{jsonize(cells["copyright_notes"].value).replace('null', '')}}</accessCondition>
	<accessCondition displayLabel="Publication Status">{{jsonize(cells["create_openurl"].value).replace('null', '')}}</accessCondition>
	<accessCondition type="distribution license">{{jsonize(cells["distribution_license"].value).replace('null', '')}}</accessCondition>
	<accessCondition displayLabel="State">{{jsonize(cells["state"].value).replace('null', '')}}</accessCondition>
	<accessCondition displayLabel="Access Rights">{{jsonize(cells["rights"].value).replace('null', '')}</accessCondition>
	<accessCondition displayLabel="Rights Statement">{{jsonize(cells["rights_statement"].value).replace('null', '')}}</accessCondition>
	
	
	
	 <genre authority="lctgm">{{jsonize(cells["genre"].value).replace('null', '')}}</genre>
	
	
	<identifier type="context key">{{jsonize(cells["context_key"].value).replace('null', '')}}</identifier>
	<identifier displayLabel="Maxey Catalog Number" type="local">{{jsonize(cells["catalog_id"].value).replace('null', '')}}</identifier>
	<identifier displayLabel="Recommended Citation">{{jsonize(cells["custom_citation"].value).replace('null', '')}}</identifier> 
	<identifier displayLabel="Local Handle" type="uri">{{jsonize(cells["local_handle"].value).replace('null', '')}}</identifier>
	<identifier displayLabel="Old Catalog Number" type="local">{{jsonize(cells["old_cat_id"].value).replace('null', '')}}</identifier>
	<identifier displayLabel="Permanent URL" type="uri">{{jsonize(cells["permanent_url"].value).replace('null', '')}}</identifier>
	<identifier displayLabel="Recommended Citation">{{jsonize(cells["recommended_citation"].value).replace('null', '')}}</identifier> 
	<identifier displayLabel="Session Number" type="local">{{jsonize(cells["session"].value).replace('null', '')}}</identifier>
	<identifier type="context key">{{jsonize(cells["context_key"].value).replace('null', '')}}</identifier>
	
	<language><languageTerm type="text">{{jsonize(cells["language"].value).replace('null', '')}}</languageTerm></language>
	
	
	<location displayLabel="Campus Location"><physicalLocation>{{jsonize(cells["campus_location"].value).replace('null', '')}}</physicalLocation></location>
	<location displayLabel="Record Series ID"><holdingSimple><copyInformation><subLocation>{{jsonize(cells["identifier"].value).replace('null', '')}}</subLocation></copyInformation></holdingSimple></location>

	 




	
	<name displayLabel="Creator(s)" type="personal"><namePart>{{jsonize(cells["authors"].value).replace('null', '')}}</namePart><role><roleTerm>Creator(s)</roleTerm></role></name>
	<name displayLabel="Instructor(s)" type="personal"><namePart>{{jsonize(cells["instructor"].value).replace('null', '')}}</namePart><affiliation>Whitman College</affiliation></name>
	<name displayLabel="Sponsor(s)" type="corporate"> <namePart>{{jsonize(cells["sponsor"].value).replace('null', '')}}</namePart><role><roleTerm>Sponsor(s)</roleTerm></role></name>
	<name displayLabel="Advisor(s)" type="personal"><namePart>{{jsonize(cells["advisor1"].value).replace('null', '')}}</namePart><role><roleTerm>Advisor(s)</roleTerm></role></name>
	<name displayLabel="Contributor(s)" type="personal"><namePart>{{jsonize(cells["contributor"].value).replace('null', '')}}</namePart><role><roleTerm>Contributor(s)</roleTerm></role></name>
	<name displayLabel="Costume Design" type="personal"><namePart>{{jsonize(cells["costume_design"].value).replace('null', '')}}</namePart><role><roleTerm>Costume Design</roleTerm></role></name>
	<name displayLabel="Cultural Affiliation" type="corporate"><namePart>{{jsonize(cells["cultural_affiliation"].value).replace('null', '')}}</namePart><role><roleTerm>Cultural Affiliation</roleTerm></role></name>
	<name displayLabel="Director" type="personal"><namePart>{{jsonize(cells["director"].value).replace('null', '')}}</namePart><role><roleTerm>Director</roleTerm></role></name>
	<name displayLabel="Donor" type="personal"><namePart>{{jsonize(cells["donor"].value).replace('null', '')}}</namePart><role><roleTerm>Donor(s)</roleTerm></role></name> 
	<name displayLabel="Endowment" type="corporate"> <namePart>{{jsonize(cells["endowment"].value).replace('null', '')}}</namePart><role><roleTerm>Endowment</roleTerm></role></name>
	<name displayLabel="Lighting Design" type="personal"><namePart>{{jsonize(cells["lighting_design"].value).replace('null', '')}}</namePart><role><roleTerm>Lighting Design</roleTerm></role></name>
	<name displayLabel="Playwright" type="personal"><namePart>{{jsonize(cells["playwright"].value).replace('null', '')}}</namePart><role><roleTerm>Playwright</roleTerm></role></name>
	<name displayLabel="Props Design" type="personal"><namePart>{{jsonize(cells["props_design"].value).replace('null', '')}}</namePart><role><roleTerm>Props Design</roleTerm></role></name>	
	<name displayLabel="Set Design" type="personal"><namePart>{{jsonize(cells["set_design"].value).replace('null', '')}}</namePart><role><roleTerm>Set Design</roleTerm></role></name>	
	<name displayLabel="Sound Design" type="personal"><namePart>{{jsonize(cells["sound_design"].value).replace('null', '')}}</namePart><role><roleTerm>Sound Design</roleTerm></role></name>	
	<name displayLabel="Stage Manager" type="personal"><namePart>{{jsonize(cells["stage_manager"].value).replace('null', '')}}</namePart><role><roleTerm>State Manager</roleTerm></role></name>	
	<name displayLabel="Stage Manager" type="personal"><namePart>{{jsonize(cells["stage_manager"].value).replace('null', '')}}</namePart><role><roleTerm>State Manager</roleTerm></role></name>
	<name displayLabel="Tech Director" type="personal"><namePart>{{jsonize(cells["tech_director"].value).replace('null', '')}}</namePart><role><roleTerm>Tech Director</roleTerm></role></name>	
	<name displayLabel="Major Department or Program" type="corporate"><namePart>{{jsonize(cells["department"].value).replace('null', '')}}</namePart><role><roleTerm>Major Department or Progra</roleTerm></role></name>
		
		
		

	<note displayLabel="Comments">{{jsonize(cells["comments"].value).replace('null', '')}}</note> 
	<note displayLabel="Insurance Value">{{jsonize(cells["insurance_value"].value).replace('null', '')}}</note>
	<note displayLabel="IBR Information">{{jsonize(cells["irb_information"].value).replace('null', '')}}</note>
	<note displayLabel="IBR Approval Number">{{jsonize(cells["irb_number"].value).replace('null', '')}}</note>
	<note displayLabel="Provenance">{{jsonize(cells["provenance"].value).replace('null', '')}}</note>
	<note type="Update Reason">{{jsonize(cells["update_reason"].value).replace('null', '')}}</note>
	

	<originInfo displayLabel="Date (exact)"><dateCreated keyDate="yes" encoding="edtf">{{jsonize(cells["mods_date_created_keydate"].value).replace('null', '')}}</dateCreated></originInfo>
	<originInfo displayLabel="Display Date"><dateOther type="mods_display_date">{{jsonize(cells["mods_display_date"].value).replace('null', '')}}</dateOther></originInfo>
	<originInfo displayLabel="OAI Harvester Date"><dateOther type="oai_harvester_date" encoding="edtf">{{jsonize(cells["oai_harvester_date"].value).replace('null', '')}}</dateOther></originInfo>
	<originInfo displayLabel="Conference Year"><dateOther type="conference_year" encoding="marc">{{jsonize(cells["conference_year"].value).replace('null', '')}}</dateOther></originInfo>
	<originInfo displayLabel="Graduation Year"><dateOther type="graduation_year">{{jsonize(cells["graduation_date"].value).replace('null', '')}}</dateOther></originInfo>
	<originInfo displayLabel="City"><place><placeTerm type="text">{{jsonize(cells["city"].value).replace('null', '')}}</placeTerm></place></originInfo>
	<originInfo displayLabel="Start Date"><dateOther type="start_date">{{jsonize(cells["start_date"].value).replace('null', '')}}</dateOther></originInfo>	
	<originInfo displayLabel="Embargo Period">
		<dateValid>%value%</dateValid>
		<dateValid encoding="edtf">{{jsonize(cells["embargo_date"].value).replace('null', '')}}</dateValid>
		<dateValid encoding="w3cdtf">{{jsonize(cells["embargo_date"].value).replace('null', '')}}</dateValid>
		</originInfo>	
	
	

	
	<physicalDescription><note displayLabel="Technology and Equipment Needs">{{jsonize(cells["equipment"].value).replace('null', '')}}</note></physicalDescription> 
	<physicalDescription displayLabel="Number of Artifacts"><extent>{{jsonize(cells["number_artifacts"].value).replace('null', '')}}</extent></physicalDescription>
	<physicalDescription displayLabel="Format"><form>{{jsonize(cells["format"].value).replace('null', '')}}</form></physicalDescription>
	
	
	<relatedItem><physicalDescription><form type="download_file_format">{{jsonize(cells["download_file_format"].value).replace('null', '')}}</form></physicalDescription></relatedItem> 
	<relatedItem displayLabel="File name ID"><note type="file_namse_id">{{jsonize(cells["file_name_id"].value).replace('null', '')}}</note></relatedItem>
	<relatedItem displayLabel="Native file size"><note type="native_filesize">{{jsonize(cells["native_filesize"].value).replace('null', '')}}</note></relatedItem>
	<relatedItem displayLabel="PDF file name"><note type="pdf_filename">{{jsonize(cells["pdf_filename"].value).replace('null', '')}}</note></relatedItem>
	<relatedItem displayLabel="PDF file size"><note type="pdf_filesize">{{jsonize(cells["pdf_filesize"].value).replace('null', '')}}</note></relatedItem>
	<relatedItem displayLabel="Production"><titleInfo><title>{{jsonize(cells["production"].value).replace('null', '')}}</title></titleInfo></relatedItem>
	<relatedItem><originInfo displayLabel="Production Decades"><dateOther qualifier="approximate" type="decade">{{jsonize(cells["production_decades"].value).replace('null', '')}}</dateOther></originInfo></relatedItem>
	<relatedItem><originInfo displayLabel="Production Year"><dateOther qualifier="approximate" type="academic_year">{{jsonize(cells["production_year"].value).replace('null', '')}}</dateOther></originInfo></relatedItem>
	 <relatedItem><name><namePart>{{jsonize(cells["collection_name"].value).replace('null', '')}}</namePart><description>collection name</description></name></relatedItem>
	<relatedItem displayLabel="Supplemental file names"><note type="supplemental_filenames">{{jsonize(cells["supplemental_filenames"].value).replace('null', '')}}</note></relatedItem>
	<relatedItem displayLabel="Supplemental file sizes"><note type="supplemental_filesizes">{{jsonize(cells["supplemental_filesize"].value).replace('null', '')}}</note></relatedItem>
	<relatedItem displayLabel="Issue"><note type="issue">{{jsonize(cells["issue"].value).replace('null', '')}}</note></relatedItem>
	<relatedItem><name><namePart>{{jsonize(cells["collection_name"].value).replace('null', '')}}
</namePart></relatedItem>
	
	
	<recordInfo displayLabel="Uploader Email"><recordContentSource>{{jsonize(cells["uploader_email"].value).replace('null', '')}}</recordContentSource></recordInfo>
	<recordInfo displayLabel="Uploader User ID"><recordContentSource>{{jsonize(cells["uploader_userid"].value).replace('null', '')}}</recordContentSource></recordInfo>
	<recordInfo displayLabel="wf_areyouuploadingaf1"><recordOrigin>{{jsonize(cells["wf_areyouuploadingaf1"].value).replace('null', '')}}</recordOrigin></recordInfo>	

	
	<subject displayLabel="Subject Headings">
		<topic>{{jsonize(cells["lc_subject"].value).replace('null', '')}}
</topic><topic authority="lcsh">{{jsonize(cells["lc_subject"].value).replace('null', '')}}
</topic></subject>

	<subject displayLabel="Subject Headings">
		<topic>{{jsonize(cells["keywords"].value).replace('null', '')}}
</topic><topic authority="lcsh">{{jsonize(cells["keywords"].value).replace('null', '')}}
</topic></subject>

	<subject displayLabel="Spatial Coverage">
		<geographic>{{jsonize(cells["coverage_spatial"].value).replace('null', '')}}
</geographic></subject>
	
	<titleInfo type="alternative"><title lang="eng">{{jsonize(cells["nonenglish_title"].value).replace('null', '')}}</title></titleInfo>
	<titleInfo><title>{{jsonize(cells["title"].value).replace('null', '')}}</title></titleInfo>
		
	
	
	<!-- 
	<location><url type="Additional Files"{{jsonize(cells["attach_additional_files"].value).replace('null', '')}}</url></location>
	<location><url type="multimedia_url">{{jsonize(cells["multimedia_url"].value).replace('null', '')}}</url></location>
	<location><url displayLabel="calc_url"{{jsonize(cells["calc_url"].value).replace('null', '')}}</url></location> 
	<location><urltype="download_url">{{jsonize(cells["download_url"].value).replace('null', '')}}</url></location>
	<location><url type="multimedia_url">{{jsonize(cells["multimedia_format"].value).replace('null', '')}}</url></location>
	<location><url type="Preview Image">{{jsonize(cells["preview_image"].value).replace('null', '')}}</url></location>
	<location displayLabel="Cover Image"><url>{{jsonize(cells["upload_cover_image"].value).replace('null', '')}}</url></location>

	
	
	<originInfo><edition type="previous versions">{{jsonize(cells["previous_versions"].value).replace('null', '')}}</edition></originInfo>
	
	<part><extent unit="pages"><total>{{jsonize(cells["pagecount"].value).replace('null', '')}}
	</total></extent></part>
	<relatedItem displayLabel="Buy Link"><location><url>{{jsonize(cells["buy_link"].value).replace('null', '')}}</url></location></relatedItem>
	
	<recordInfo><recordInfoNote type="file_list">{{jsonize(cells["file_list"].value).replace('null', '')}}</recordInfoNote></recordInfo>
	<typeOfResource displayLabel="Type of Work">{{jsonize(cells["type_of_work"].value).replace('null', '')}}</typeOfResource>
	<typeOfResource displayLabel="Type of Work">{{jsonize(cells["work_type"].value).replace('null', '')}}</typeOfResource>

		-->
		
		
	
	
	
	
</mods>
