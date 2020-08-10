<?xml version="1.0" encoding="UTF-8"?>
	
	<rdf:RDF xmlns:rdf="http://www.w3.org/1999/02/22-rdf-syntax-ns#" 
		xmlns:rdfs="http://www.w3.org/2000/01/rdf-schema#" 
		xmlns:base="http://www.animals.fake/animals#" 
		xmlns:dc="http://purl.org/dc/elements/1.1/" 
		xmlns:schema="http://schema.org/" 
		xmlns:reg="http://rdaregistry.info/Elements/u/" 
		xmlns:madsrdf="http://www.loc.gov/mads/rdf/v1"
		xmlns:bf="http://id.loc.gov/ontologies/bibframe/"
		xmlns:dbpedia="http://dbpedia.org/ontology/"
		xmlns:wikidata="http://www.wikidata.org/entity/"
		xmlns:foaf="http://xmlns.com/foaf/0.1/"
		xmlns:bibo="http://purl.org/ontology/bibo/"
		xmlns:premis="http://www.loc.gov/premis/rdf/v3/">
		<rdf:Description rdf:about="example.org">
	
			
			<dc:abstract>{{jsonize(cells["abstract"].value).replace('null', '')}}	</dc:abstract>
			<dc:accessRights>{{jsonize(cells["access_condition"].value).replace('null', '')}}</dc:accessRights>
			<dc:created>{{jsonize(cells["mods_date_created_keydate"].value).replace('null', '')}}</dc:created>
			<dc:date>{{jsonize(cells["mods_display_date"].value).replace('null', '')}}</dc:date>
			<dc:spatial>{{jsonize(cells["city"].value).replace('null', '')}}</dc:spatial>
			<dc:alternative>{{jsonize(cells["nonenglish_title"].value).replace('null', '')}}</dc:alternative>
			<dc:title>{{jsonize(cells["title"].value).replace('null', '')}}</dc:title>
			<dc:type>{{jsonize(cells["work_type"].value).replace('null', '')}}</dc:type>
			<dc:extent>{{jsonize(cells["extent"].value).replace('null', '')}}</dc:extent>
			<dc:language>{{jsonize(cells["language"].value).replace('null', '')}}</dc:language>
			<dc:identifier>{{jsonize(cells["context_key"].value).replace('null', '')}}</dc:identifier>
			<dc:subject>{{jsonize(cells["keywords"].value).replace('null', '')}}</dc:subject>
			<dc:rights>{{jsonize(cells["rights"].value).replace('null', '')}}
			</dc:rights>
			
			
			<madsrdf:csp>{{jsonize(cells["advisor1"].value).replace('null', '')}}</madsrdf:csp>	
			<madsrdf:ctb>{{jsonize(cells["contributor"].value).replace('null', '')}}</madsrdf:ctb>
			<madsrdf:cst>{{jsonize(cells["costume_design"].value).replace('null', '')}}</madsrdf:cst>
			<madsrdf:drt>{{jsonize(cells["director"].value).replace('null', '')}}</madsrdf:drt>
			<madsrdf:dnr>{{jsonize(cells["donor"].value).replace('null', '')}}</madsrdf:dnr>
			<madsrdf:aus>{{jsonize(cells["playwright"].value).replace('null', '')}}</madsrdf:aus>
			
			
			<reg:p60324>{{jsonize(cells["oai_harvester_date"].value).replace('null', '')}}</reg:p60324>
			<reg:p60526>{{jsonize(cells["conference_year"].value).replace('null', '')}}</reg:p60526>
			<reg:p60514>{{jsonize(cells["graduation_date"].value).replace('null', '')}}</reg:p60514>
			<reg:p60095>{{jsonize(cells["cultural_affiliation"].value).replace('null', '')}}</reg:p60095>
			
			
			
			
			
			<schema:contentLocation>{{jsonize(cells["campus_location"].value).replace('null', '')}</schema:contentLocation>
			<schema:comment>{{jsonize(cells["comments"].value).replace('null', '')}}</schema:comment>
			<schema:identifier>{{jsonize(cells["permanent_url"].value).replace('null',</schema:identifier>
			<schema:genre>{{jsonize(cells["genre"].value).replace('null', '')}}</schema:genre>
			<schema:department>{{jsonize(cells["department"].value).replace('null', '')}}
			</schema:department>
			<schema:availabilityStarts>{{jsonize(cells["embargo_date"].value).replace('null', '')}}</schema:availabilityStarts>
			
			
			<bf:identifiedBy>{{jsonize(cells["catalog_id"].value).replace('null', '')}}</bf:identifiedBy>
			
			
		</rdf:Description>
		</rdf:RDF>