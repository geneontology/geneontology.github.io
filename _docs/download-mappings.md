---
title: Cross-references of external classification systems to GO
permalink: /docs/download-mappings/
redirect_from: /page/download-mappings
---

# Cross-references to external classification systems
Gene Ontology terms are mapped to commonly used bioinformatics resources whenver possible. These mappings (or "cross-references") create a network of information that integrate GO and its annotations with other biological databases and resources. 

External classification systems mapped to GO terms: 

|**Database resource** |**Scope**|**Relevant GO aspect(s)**|**Direct access to mapping file(s)**|
|--------|---------|---------|---------|
|[Enzyme Commission (EC)](https://enzyme.expasy.org/){:target="blank"}| Catalytic reactions| Molecular Function |[ec2go](https://geneontology.org/external2go/ec2go)|
|[KEGG: Kyoto Encyclopaedia of Genes and Genomes ](http://www.genome.jp/kegg/){:target="blank"} | Catalytic reactions |Molecular Function|[kegg_reaction2go](https://geneontology.org/external2go/kegg_reaction2go)|
|[HAMAP](http://www.expasy.org/sprot/hamap/){:target="blank"} | High-Quality Automated and Manual Annotation of Microbial Proteomes |All aspects | [hamap2go](https://geneontology.org/external2go/hamap2go) |
|[InterPro](http://www.ebi.ac.uk/interpro/){:target="blank"} | Protein families, domains and functional sites. Ecnompasses contributing databases: [PantherDB](https://www.pantherdb.org/), [PFAM](http://pfam.xfam.org/), [PIRSF](https://proteininformationresource.org/pirsf/), [PRINTS], [PROSITE](https://prosite.expasy.org/) and [SMART](https://smart.embl-heidelberg.de/) |All aspects | [interpro2go](https://geneontology.org/external2go/interpro2go)|
|[MetaCyc](http://metacyc.org/){:target="blank"} | Biological pathways and catalytic reactions |Molecular Function & Biological Process | [metacyc2go](https://geneontology.org/external2go/metacyc2go)|
|[Reactome](http://www.reactome.org/){:target="blank"} | Events and catalyst activities|Molecular Function  |[reactome2go](https://geneontology.org/external2go/reactome2go)|
|[Rfam - RNA families](http://rfam.xfam.org/){:target="blank"}<br>| RNA entities| All aspects| [rfam2go](https://geneontology.org/external2go/rfam2go)|
|[Rhea](https://www.rhea-db.org/){:target="blank"}| Catalytic reactions | Molecular Function|[rhea2go](https://geneontology.org/external2go/rhea2go)|
|[UM-BBD](http://eawag-bbd.ethz.ch/aboutBBD.html){:target="blank"} | Biocatalysis/Biodegradation Database: enzymes, reactions and pathways |Molecular Function  & Biological Process|[um-bbd_enzymeid2go](https://geneontology.org/external2go/um-bbd_enzymeid2go)<br>[um-bbd_reactionid2go](https://geneontology.org/external2go/um-bbd_reactionid2go)<br>[um-bbd_pathwayid2go](https://geneontology.org/external2go/um-bbd_pathwayid2go)  |
|[UniProt Keywords](https://www.uniprot.org/keywords/){:target="blank"}| Mapping of GO terms to UniProt Knowledgebase keywords. | All aspects| [uniprotkb_kw2go](https://geneontology.org/external2go/uniprotkb_kw2go)|
|[UniProt Subcellular location](https://www.uniprot.org/locations/){:target="blank"}| UniProt Subcellular location terms | Cellular Component| [uniprotkb_sl2go](https://geneontology.org/external2go/uniprotkb_sl2go)|
|[UniRules](https://www.uniprot.org/help/unirule){:target="blank"}|UniProt Automatic Annotation pipeline| All aspects| [unirule2go](https://geneontology.org/external2go/unirule2go)|
[Wikipedia](https://www.wikipedia.org/){:target="blank"} | General | All aspects | [wikipedia2go](https://current.geneontology.org/ontology/external2go/wikipedia2go)

Direct access to the mappings file directory: [https://current.geneontology.org/ontology/external2go/](https://current.geneontology.org/ontology/external2go/).


## Cross-references files format

+ Header describing the date generated and the GO release used, for example:

     `! Generated on 2018-10-05T08:40Z from the ontology 'go' with data version: 'releases/YYYY-MM-DD'`

+ Each cross-reference is on a different line, in the format:

     `database:term identifier (id/name) > GO:GO term name ; GO:id`

     For example: `EC:1.1.1.1 > GO:alcohol dehydrogenase (NAD+) activity ; GO:0004022`

## Mapping types & cardinality
+ The cardinality of some of cross-references can be many-to-many; others are restricted.
+ Cross-references can be one of 4 types: exact, broad, narrow general database cross references
     + **Exact database cross references**: GO and cross reference object have the same meaning.
          + Cardinality: 1:1 
     + **Narrow database cross references**: The concept represented by the cross-reference represents a *narrower* or more specific concept than the GO term.
          + Cardinality: 1 GO:n narrow cross-references
     + **Broad database cross references**: The concept represented by the cross-reference represents a *broader* or more general concept than the GO term.
          + Cardinality: n:n 
     + **Related database cross references**: The concept represented by the cross-reference is broad in some aspect, narrow in another. 
          + Cardinality: n:n 
+ Cross references deprecated in the source database should not be included in GO. 

## Mapping types in the ontology files
The type of each mapping is given on the GO term as a property value using the [SKOS](https://www.w3.org/TR/skos-reference/#mapping){:target="blank"} mapping vocabulary:

| **Mapping type** | **SKOS property** | **Also listed as `xref` and in the x2go files?** |
|---------|---------|---------|
| Exact | `skos:exactMatch` | Yes |
| Narrow (the external concept is more specific than the GO term) | `skos:narrowMatch` | Yes |
| Broad (the external concept is more general than the GO term) | `skos:broadMatch` | No |
| Related | `skos:relatedMatch` | No |

Exact and narrow mappings continue to be provided as `xref` values, matching the mappings in the external2go files listed above. **Broad and related mappings are only available as SKOS property values**: a tool that reads only the `xref` tags, or only the x2go files, will not see them.

For example, in the OBO file:

```
[Term]
id: GO:0000140
name: acylglycerone-phosphate reductase (NADP+) activity
...
xref: EC:1.1.1.101
xref: MetaCyc:ACYLGLYCERONE-PHOSPHATE-REDUCTASE-RXN
xref: MetaCyc:RXN-15046
xref: RHEA:17341
xref: RHEA:36175
...
property_value: skos:exactMatch EC:1.1.1.101
property_value: skos:exactMatch MetaCyc:ACYLGLYCERONE-PHOSPHATE-REDUCTASE-RXN
property_value: skos:exactMatch RHEA:17341
property_value: skos:narrowMatch MetaCyc:RXN-15046
property_value: skos:narrowMatch RHEA:36175
```

Not every `xref` has a corresponding SKOS property value: cross-references without one have not been assigned a mapping type.

The header of the OBO file contains `idspace` tags giving the URI expansion of each cross-reference prefix (for example `idspace: EC http://purl.uniprot.org/enzyme/`), which can be used to convert mapping values to URIs.

These additions were announced in [go-announcements#1040](https://github.com/geneontology/go-announcements/issues/1040){:target="blank"}.

## Using and citing cross-references and mappings
If you have used a mapping in a publication or presentation, please ensure that you cite both the GO knowledgebase and the source of the mapping. See the [GO citation guide](/docs/go-citation-policy/) for citing the GO knowledgebase.


