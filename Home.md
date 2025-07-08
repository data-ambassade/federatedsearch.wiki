# Welcome to the federatedsearch wiki!

Federated search is an enabling facility for the finding of datasets and associated data. A key capability is finding datasets and distributions. Distributions describe the technical wat of getting to the data. This can be a download, webservice, dataservice in any format. The DCAT standard is used as the standard for describing datasets. Further the European Data Spaces framework and the European Interoperability frameworks serve as a reference. 

## Functionality
Datasets do have title, descriptions, keywords, licenses (explaining what you are allowed to do with the data) and one of more theme's.

One can search either lexical (words) or semantically (natural language). 

<img width="1178" alt="image" src="https://github.com/user-attachments/assets/74a8d2a2-bdc5-4e5f-a553-596544d8c8c9" />

## Source of the search
The search screen will call a generic API delivering the actual results. In the generic API the mapping is done to custom API's. In the first release we will use the federation API of OpenCatalogi with custom faceting. In later releases the faceting will be done with faceting from OpenRegisters (https://github.com/ConductionNL/openregister/blob/development/website/docs/automatic-facets.md).

An example of the federation API: https://rotterdam.accept.commonground.nu/apps/opencatalogi/api/federation/publications?_search=Voetgangers&_page=1&_limit=20&_facetable=true&_aggregate=true&_extend%5B%5D=%40self.schema. Documentation link will follow.
