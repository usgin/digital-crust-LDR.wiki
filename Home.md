## Guides
- https://confluence.csiro.au/public/VOCAB
- https://github.com/UKGovLD/registry-core/wiki
- http://ukgovld.github.io/ukgovldwg/guides/registry.html

## Examples of Other Registries
- http://environment.data.gov.au/def
- http://registry.it.csiro.au/
- http://registry.it.csiro.au/sandbox/_student
- http://environment.data.gov.uk/registry/
- http://location.data.gov.uk/registry/
- http://registry-training.epimorphics.net/registry/
- http://codes.wmo.int/

## Tips
To create the skos:member list at the top of the ttl file:

In Notepad++ copy body to a new document and apply the following Find and Replace. Then copy the result back to the original file. There will be a small amount of cleanup left to do for the skos:member list.

Find what:

>( a skos:Concept.*?)^<

OR

>( a owl:Class.*?)^<

Replace with:

> ; \r  skos:member <


Turn on Regular Expression and check matches newline



----------------


For RegistryConcepts, Measure Class got fields from http://vocabulary.odm2.org/unitstype/	