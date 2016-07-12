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

## Creating the Turtle Files From Excel
- Download, install and run [OpenRefine](openrefine.org/)
- Create a project with the Excel file
- On the Undo/Redo tab on the left click Apply
- Paste in the contents of the RDF Skeleton `json` file matching the chosen Excel file
- Perform Operations
- If any changes need to be made to the RDF Skeleton in Edit RDF Skeleton, make sure to Extract the last step (from the Undo/Redo tab) and save the json in the RDF Skeleton json file.
- Export as Turtle
- See the Tips section below to create the `skos:member` list at the top of the Turtle file

## Creating the LDR
- Open `upload.sh` and fill in the username and password.
- Make sure the IP address of LDR location is correct. (`http://resources.usgin.org/uri-gin/dtr/` redirects to this IP but using the domain for upload doesn't work)
- Run `upload.sh`

`$ ./upload.sh`

## Tips
To create the `skos:member` list at the top of the `ttl` file:

In Notepad++ copy body to a new document and apply the following Find and Replace. Then copy the result back to the original file. There will be a small amount of cleanup left to do for the `skos:member` list.

Find what:

`>( a skos:Concept.*?)^<`

OR

`>( a owl:Class.*?)^<`

Replace with:

`> ; \r  skos:member <`


Turn on Regular Expression and check matches newline



----------------


For RegistryConcepts, Measure Class got fields from http://vocabulary.odm2.org/unitstype/	