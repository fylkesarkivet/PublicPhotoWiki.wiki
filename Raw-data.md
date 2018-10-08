Photo metadata is publically available as raw data. It is available as open linked data in the format of RDF Turtle. 

This link list all photos that we have in our web archive: https://photo-raw-data.fylkesarkivet.no/photo/rdf-turtle/version-code-graph

Each photo (thing) has a permanent link that is globally unique. This identifier makes it possible to link to our photos from any system.

Each identifier comes with a metadata version code. It changes when metadata about the thing have changed in our web archive.

Both photos that have published metadata, and the ones that have not, is in the list.

Deleted photos will just disappear from the list.

Any request to a permanent photo identifier will redirect to our publically available presentation page for the photo, unless the request ask for "Content-Type", "text/turtle", in the header.

“Content-Type: text/turtle” requests will redirect to the public available metadata we have about the photo.

Example link:

In order to parse the RDF Turtle format, we recommend using dotNetRDF, a complete library for parsing, managing, querying and writing RDF. See their documentation on GitHub for examples on how to do this.
