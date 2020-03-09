Step 1: create all materializations

```
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX mydata: <http://example.com/resource/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX pmbb: <http://www.itmat.upenn.edu/biobank/>
Prefix obo: <http://purl.obolibrary.org/obo/>
prefix graphBuilder: <http://graphBuilder.org/>
insert
{
    graph pmbb:cached_mondo_icd_mappings
    {
        ?mapItem a graphBuilder:cachedMapping .
        ?mapItem graphBuilder:hasMondoTerm ?mondoSub .
        ?mapItem graphBuilder:hasIcdTerm ?icdLeaf .
        ?mapItem graphBuilder:mondoLabel ?ml .
        ?mapItem graphBuilder:pathFamily ?pathFamily .
        ?mapItem graphBuilder:assertionOrientation ?assertionOrientation .
        ?mapItem graphBuilder:assertedPredicate ?assertedPredicate .
        ?mapItem graphBuilder:icdVersion ?icdVer .
        ?mapItem graphBuilder:icdAsString ?icdCode .
        ?mapItem graphBuilder:icdLabel ?icdLabel .
    }
}
#select distinct
#?mondo ?mondoSub ?ml ?pathFamily ?assertionOrientation ?assertedPredicate ?icdLeaf ?icdVer ?icdCode ?icdLabel
where {
    bind (uri(CONCAT("http://graphBuilder.org/",sha256(concat(str(?mondoSub),str(?pathFamily),str(?assertionOrientation),str(?assertedPredicate),str(?icdLeaf))))) as ?mapItem)
    graph <http://purl.obolibrary.org/obo/mondo.owl> {
        ?mondoSub rdfs:label ?ml ;
           <http://www.geneontology.org/formats/oboInOwl#id> ?mid
    }
    # this indirectly assures that all included MonDO terms are subclasses of the top level MonDO class
    graph <http://example.com/resource/diseaseDepth> {
        ?mondoSub mydata:diseaseDepth  ?approxDepth
    }
    {
        bind("mondo->icd" as ?pathFamily)
        {
            {
                graph <http://example.com/resource/ICD10TransitiveSubClasses> {
                    ?icdLeaf rdfs:subClassOf ?icd
                }
                graph <http://purl.bioontology.org/ontology/ICD10CM/> {
                    ?icdLeaf skos:notation ?icdCode .
                    ?icdLeaf skos:prefLabel ?icdLabel .
                }
                bind("ICD10" as ?icdVer)
            }
            union
            {
                graph <http://example.com/resource/ICD9DiseaseInjuryTransitiveSubClasses> {
                    ?icdLeaf rdfs:subClassOf ?icd
                }
                graph <http://purl.bioontology.org/ontology/ICD9CM/> {
                    ?icdLeaf skos:notation ?icdCode .
                    ?icdLeaf skos:prefLabel ?icdLabel .
                }
                bind("ICD9" as ?icdVer)
            }
        }
        {
            {
                graph <http://example.com/resource/rewrites_MonDO_subject> {
                    ?mondoSub ?assertedPredicate ?icd .
                }
                bind("forward" as ?assertionOrientation)
            }
            union
            {
                graph <http://example.com/resource/rewrites_MonDO_object> {
                    ?mondoSub ?assertedPredicate ?icd .
                }
                bind("reverse" as ?assertionOrientation)
            }
        }
    }
    UNION
    {
        bind("mondo->CUI->icd" as ?pathFamily)
        {
            {
                graph <http://example.com/resource/ICD10TransitiveSubClasses> {
                    ?icdLeaf rdfs:subClassOf ?icd
                }
                graph <http://purl.bioontology.org/ontology/ICD10CM/> {
                    ?icdLeaf skos:notation ?icdCode .
                    ?icdLeaf skos:prefLabel ?icdLabel .
                }
                bind("ICD10" as ?icdVer)
            }
            union
            {
                graph <http://example.com/resource/ICD9DiseaseInjuryTransitiveSubClasses> {
                    ?icdLeaf rdfs:subClassOf ?icd
                }
                graph <http://purl.bioontology.org/ontology/ICD9CM/> {
                    ?icdLeaf skos:notation ?icdCode .
                    ?icdLeaf skos:prefLabel ?icdLabel .
                }
                bind("ICD9" as ?icdVer)
            }
        }
            graph <http://example.com/resource/materializedCui> {
            ?cui a mydata:materializedCui .
            ?icd mydata:materializedCui ?cui .
        }
        {
            {
                graph <http://example.com/resource/rewrites_MonDO_subject> {
                    ?mondoSub ?assertedPredicate ?cui .
                }
                bind("forward" as ?assertionOrientation)
            }
            union
            {
                graph <http://example.com/resource/rewrites_MonDO_object> {
                    ?mondoSub ?assertedPredicate ?cui .
                }
                bind("reverse" as ?assertionOrientation)
            }
        }
    }
    UNION
    {
        bind("mondo->snomed->CUI->icd" as ?pathFamily)
        {
            {
                graph <http://example.com/resource/ICD10TransitiveSubClasses> {
                    ?icdLeaf rdfs:subClassOf ?icd
                }
                graph <http://purl.bioontology.org/ontology/ICD10CM/> {
                    ?icdLeaf skos:notation ?icdCode .
                    ?icdLeaf skos:prefLabel ?icdLabel .
                }
                bind("ICD10" as ?icdVer)
            }
            union
            {
                graph <http://example.com/resource/ICD9DiseaseInjuryTransitiveSubClasses> {
                    ?icdLeaf rdfs:subClassOf ?icd
                }
                graph <http://purl.bioontology.org/ontology/ICD9CM/> {
                    ?icdLeaf skos:notation ?icdCode .
                    ?icdLeaf skos:prefLabel ?icdLabel .
                }
                bind("ICD9" as ?icdVer)
            }
        }
        graph <http://example.com/resource/materializedCui> {
            ?icd mydata:materializedCui ?cui .
            ?snomed mydata:materializedCui ?cui .
        }
        graph <http://example.com/resource/SnomedDiseaseTransitiveSubClasses> {
            ?snomed rdfs:subClassOf ?sParent .
        }
        {
            {
                graph <http://example.com/resource/rewrites_MonDO_subject> {
                    ?mondoSub ?assertedPredicate ?sParent .
                }
                bind("forward" as ?assertionOrientation)
            }
            union
            {
                graph <http://example.com/resource/rewrites_MonDO_object> {
                    ?mondoSub ?assertedPredicate ?sParent .
                }
                bind("reverse" as ?assertionOrientation)
            }
        }
    }
    UNION
    {
        bind("mondo->snomed->NLM mappings->icd9" as ?pathFamily)
        {
            graph <http://example.com/resource/ICD9DiseaseInjuryTransitiveSubClasses> {
                ?icdLeaf rdfs:subClassOf ?icd
            }
            graph <http://purl.bioontology.org/ontology/ICD9CM/> {
                ?icdLeaf skos:notation ?icdCode .
                ?icdLeaf skos:prefLabel ?icdLabel .
            }
            bind("ICD9" as ?icdVer)
        }
        graph <https://www.nlm.nih.gov/research/umls/mapping_projects/icd9cm_to_snomedct.html> {
            ?icd <https://www.nlm.nih.gov/research/umls/mapping_projects/icd9cm_to_snomedct.html> ?snomed
        }
        graph <http://example.com/resource/SnomedDiseaseTransitiveSubClasses> {
            ?snomed rdfs:subClassOf ?sParent .
        }
        {
            {
                graph <http://example.com/resource/rewrites_MonDO_subject> {
                    ?mondoSub ?assertedPredicate ?sParent .
                }
                bind("forward" as ?assertionOrientation)
            }
            union
            {
                graph <http://example.com/resource/rewrites_MonDO_object> {
                    ?mondoSub ?assertedPredicate ?sParent .
                }
                bind("reverse" as ?assertionOrientation)
            }
        }
    }
}
```

Step 2: make axiom statements

```
insert
{
	graph pmbb:cached_mondo_icd_mappings
	{
		?mapItem graphBuilder:isRare ?rareBool .
	}
}
where
{
	graph pmbb:cached_mondo_icd_mappings
	{
		?mapItem a graphBuilder:cachedMapping .
		?mapItem graphBuilder:hasMondoTerm ?mondoTerm . 
	}
	Optional
	{
		graph <http://example.com/resource/MondoTransitiveSimpleScoEqcAxioms>
		{
			?mondoTerm obo:RO_0002573 obo:MONDO_0021136 .
			bind (true as ?rare)
		}
	}
	bind (if (bound(?rare),?rare,false) as ?rareBool)
}
```

```
insert
{
	graph pmbb:cached_mondo_icd_mappings
	{
		?mapItem graphBuilder:isSyndromic ?syndromicBool .
	}
}
where
{
	graph pmbb:cached_mondo_icd_mappings
	{
		?mapItem a graphBuilder:cachedMapping .
		?mapItem graphBuilder:hasMondoTerm ?mondoTerm . 
	}
	Optional
	{
		graph <http://example.com/resource/MondoTransitiveSimpleScoEqcAxioms>
		{
			?mondoTerm obo:RO_0002573 obo:MONDO_0021127 .
			bind (true as ?syndromic)
		}
	}
	bind (if (bound(?syndromic),?syndromic,false) as ?syndromicBool)
}
```

```
insert
{
	graph pmbb:cached_mondo_icd_mappings
	{
		?mapItem graphBuilder:isCongenital ?congenitalBool .
	}
}
where
{
	graph pmbb:cached_mondo_icd_mappings
	{
		?mapItem a graphBuilder:cachedMapping .
		?mapItem graphBuilder:hasMondoTerm ?mondoTerm . 
	}
	Optional
	{
		graph <http://example.com/resource/MondoTransitiveSimpleScoEqcAxioms>
		{
			?mondoTerm obo:RO_0002573 obo:MONDO_0021140 .
			bind (true as ?congenital)
		}
	}
	bind (if (bound(?congenital),?congenital,false) as ?congenitalBool)
}
```

Step 3: materialize only leaf node mappings
```
insert
{
    graph pmbb:cached_mondo_icd_mappings_LEAFONLY
    {
        ?mapItem a graphBuilder:cachedMapping .
        ?mapItem graphBuilder:hasMondoTerm ?mondoSub .
        ?mapItem graphBuilder:hasIcdTerm ?icdLeaf .
        ?mapItem graphBuilder:mondoLabel ?mondoLabel .
        ?mapItem graphBuilder:pathFamily ?pathFamily .
        ?mapItem graphBuilder:assertionOrientation ?assertionOrientation .
        ?mapItem graphBuilder:assertedPredicate ?assertedPredicate .
        ?mapItem graphBuilder:icdVersion ?icdVer .
        ?mapItem graphBuilder:icdAsString ?icdCode .
        ?mapItem graphBuilder:icdLabel ?icdLabel .
        ?mapItem graphBuilder:isRare ?rare .
        ?mapItem graphBuilder:isCongenital ?congenital .
        ?mapItem graphBuilder:isSyndromic ?syndromic .
    }
}
where
{
graph pmbb:cached_mondo_icd_mappings
{
?mapItem a graphBuilder:cachedMapping .
?mapItem graphBuilder:hasMondoTerm ?mondoSub .
?mapItem graphBuilder:hasIcdTerm ?icdLeaf .
?mapItem graphBuilder:mondoLabel ?mondoLabel .
?mapItem graphBuilder:pathFamily ?pathFamily .
?mapItem graphBuilder:assertionOrientation ?assertionOrientation .
?mapItem graphBuilder:assertedPredicate ?assertedPredicate .
?mapItem graphBuilder:icdVersion ?icdVer .
?mapItem graphBuilder:icdAsString ?icdCode .
?mapItem graphBuilder:icdLabel ?icdLabel .
?mapItem graphBuilder:isRare ?rare .
?mapItem graphBuilder:isCongenital ?congenital .
?mapItem graphBuilder:isSyndromic ?syndromic .
}

minus
{
graph pmbb:cached_mondo_icd_mappings
{
?mapItem2 a graphBuilder:cachedMapping .
?mapItem2 graphBuilder:hasMondoTerm ?mondoSub2 .
?mapItem2 graphBuilder:hasIcdTerm ?icdLeaf .   
}
graph <http://example.com/resource/MondoTransitiveSubClasses>
{
?mondoSub2 rdfs:subClassOf ?mondoSub .
filter (?mondoSub2 != ?mondoSub)
}
}

}
```

Create materialized count of number of ICD mappings for each Mondo Term
```
insert
{
    graph pmbb:countIcdMappingsPerMondoTerm
    {
        ?mondo pmbb:hasIcdMappingCount ?count .
    }
}
#select ?mondo ?count
where
{
    select ?mondo (count (distinct ?icd) as ?count) where
    {
        graph <http://www.itmat.upenn.edu/biobank/cached_mondo_icd_mappings>
        {
            ?mapping a <http://graphBuilder.org/cachedMapping> .
            ?mapping <http://graphBuilder.org/hasMondoTerm> ?mondo .
            ?mapping <http://graphBuilder.org/hasIcdTerm> ?icd .
        }
    }
    group by ?mondo
}
```

Create materializations for the depth/reverse mapping count formula (this query takes a long time to run, and the log function used is specific to GraphDb)
```prefix graphBuilder: <http://graphBuilder.org/>
PREFIX pmbb: <http://www.itmat.upenn.edu/biobank/>
PREFIX mydata: <http://example.com/resource/>
PREFIX ofn: <http://www.ontotext.com/sparql/functions/>
insert
{
    graph pmbb:cached_mondo_icd_mappings_depthTimesMappingCountFormulaOnly
    {
        ?mappingToInsert a graphBuilder:cachedMapping .
        ?mappingToInsert graphBuilder:hasMondoTerm ?mondo .
        ?mappingToInsert graphBuilder:hasIcdTerm ?icd .
        ?mappingToInsert graphBuilder:mondoLabel ?ml .
        ?mappingToInsert graphBuilder:pathFamily ?pathFamily .
        ?mappingToInsert graphBuilder:assertionOrientation ?assertionOrientation .
        ?mappingToInsert graphBuilder:assertedPredicate ?assertedPredicate .
        ?mappingToInsert graphBuilder:icdVersion ?icdVer .
        ?mappingToInsert graphBuilder:icdAsString ?icdCode .
        ?mappingToInsert graphBuilder:icdLabel ?icdLabel .
        ?mappingToInsert graphBuilder:isRare ?rare .
        ?mappingToInsert graphBuilder:isCongenital ?congenital .
        ?mappingToInsert graphBuilder:isSyndromic ?syndromic .
    }
}
Where
{
    graph pmbb:cached_mondo_icd_mappings
    {
        ?mapping a graphBuilder:cachedMapping .
        ?mapping graphBuilder:hasMondoTerm ?mondo .
        ?mapping graphBuilder:hasIcdTerm ?icd .
        ?mapping graphBuilder:mondoLabel ?ml .
        ?mapping graphBuilder:pathFamily ?pathFamily .
        ?mapping graphBuilder:assertionOrientation ?assertionOrientation .
        ?mapping graphBuilder:assertedPredicate ?assertedPredicate .
        ?mapping graphBuilder:icdVersion ?icdVer .
        ?mapping graphBuilder:icdAsString ?icdCode .
        ?mapping graphBuilder:icdLabel ?icdLabel .
        ?mapping graphBuilder:isRare ?rare .
        ?mapping graphBuilder:isCongenital ?congenital .
        ?mapping graphBuilder:isSyndromic ?syndromic .
    }
    graph pmbb:countIcdMappingsPerMondoTerm
    {
        ?mondo pmbb:hasIcdMappingCount ?mondoToIcdCount .
    }
    graph <http://example.com/resource/diseaseDepth>
    {
        ?mondo mydata:diseaseDepth ?mondoDepth .
    }
    # the number here is the total number of distinct mapped ICD codes in the repository
    bind (?mondoDepth*((ofn:log(76829/?mondoToIcdCount))/(ofn:log(2))) as ?formulaResult)
   
    optional
    {
        graph pmbb:cached_mondo_icd_mappings
        {
            ?mapping2 a graphBuilder:cachedMapping .  
            ?mapping2 graphBuilder:hasMondoTerm ?mondo2 .
            ?mapping2 graphBuilder:hasIcdTerm ?icd .
        }
        graph pmbb:countIcdMappingsPerMondoTerm
        {
            ?mondo2 pmbb:hasIcdMappingCount ?mondoToIcdCount2 .
        }
        graph <http://example.com/resource/diseaseDepth>
        {
            ?mondo2 mydata:diseaseDepth ?mondoDepth2 .
        }
        bind (?mondoDepth2*((ofn:log(76829/?mondoToIcdCount2))/(ofn:log(2))) as ?formulaResult2)
        filter (?formulaResult2 > ?formulaResult)
    }
    Bind (if (!bound(?mapping2), ?mapping, ?unbound) as ?mappingToInsert)
}
```

Create additional types of higher specificity (useful for Neo4j cypher queries)

```
PREFIX owl: <http://www.w3.org/2002/07/owl#>
Prefix graphBuilder: <http://graphBuilder.org/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
insert
{
    graph graphBuilder:moreSpecificTypes
    {
        ?snomedClass a graphBuilder:snomedDisorderClass .
    }
}
Where
{
    #graph <http://purl.bioontology.org/ontology/SNOMEDCT_US/>
    graph <http://purl.bioontology.org/ontology/SNOMEDCT/>
    {
        ?snomedClass a owl:Class .
        #?snomedClass rdfs:subClassOf* <http://purl.bioontology.org/ontology/SNOMEDCT_US/64572001>
        ?snomedClass rdfs:subClassOf* <http://purl.bioontology.org/ontology/SNOMEDCT/64572001>
    }
}
```

```
PREFIX owl: <http://www.w3.org/2002/07/owl#>
Prefix graphBuilder: <http://graphBuilder.org/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
insert
{
    graph graphBuilder:moreSpecificTypes
    {
        ?mondoClass a graphBuilder:mondoDiseaseClass .
    }
}
Where
{
    graph <http://purl.obolibrary.org/obo/mondo.owl>
    {
        ?mondoClass a owl:Class .
        ?mondoClass rdfs:subClassOf* <http://purl.obolibrary.org/obo/MONDO_0000001>
    }
}
```

```
PREFIX owl: <http://www.w3.org/2002/07/owl#>
Prefix graphBuilder: <http://graphBuilder.org/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
insert
{
    graph graphBuilder:moreSpecificTypes
    {
        ?icd9class a graphBuilder:icd9Class .
    }
}
Where
{
    graph <http://purl.bioontology.org/ontology/ICD9CM/>
    {
        ?icd9class a owl:Class .
        filter(STRSTARTS(str(?icd9class), "http://purl.bioontology.org/ontology/ICD9CM/"))
    }
}
```

```
PREFIX owl: <http://www.w3.org/2002/07/owl#>
Prefix graphBuilder: <http://graphBuilder.org/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
insert
{
    graph graphBuilder:moreSpecificTypes
    {
        ?icd10class a graphBuilder:icd10Class .
    }
}
Where
{
    graph <http://purl.bioontology.org/ontology/ICD10CM/>
    {
        ?icd10class a owl:Class .
        filter(STRSTARTS(str(?icd10class), "http://purl.bioontology.org/ontology/ICD10CM/"))
    }
}
```