# Raw data

Photo metadata from our [web archive](https://foto.fylkesarkivet.no/) is publically available as [raw data](https://en.wikipedia.org/wiki/Raw_data). It is available as open [linked data](https://en.wikipedia.org/wiki/Linked_data) in the format of [RDF Turtle](https://www.w3.org/TR/turtle/).

## Permanent link

Each photo (thing) has a permanent link that is globally unique. This identifier makes it possible to link to our photos from any system.

Example:

```
https://resource.fylkesarkivet.no/photo/b11f3a42-d44d-445a-bb20-3ff8d7285c2c#
```

### Permanent link redirect

Any request to a permanent photo identifier will redirect to our publically available presentation page for the photo, unless the request ask for "Content-Type", "text/turtle", in the header.

“Content-Type: text/turtle” requests will redirect to the public available metadata we have about the photo.

Example:

```
https://photo-raw-data.fylkesarkivet.no/photo/rdf-turtle/b11f3a42-d44d-445a-bb20-3ff8d7285c2c
```

## Photo list

This link list all photos in the web archive:

```
https://photo-raw-data.fylkesarkivet.no/photo/rdf-turtle/version-code-graph
```

### Version code

Each identifier comes with a metadata version code. It changes when metadata about the thing have changed in our web archive.

Example:

```
<https://resource.fylkesarkivet.no/photo/b11f3a42-d44d-445a-bb20-3ff8d7285c2c#> <https://ontology.fylkesarkivet.no/photo#DataVersion> "AAAAAAAAB9E=".
```

### Q: What photos are listed in the graph?

A: Both photos that have published metadata, and the ones that have not, is in the list.

### Q: How are deleted photos detected?

A: Deleted photos will just disappear from the list.

## Parse RDF Turtle format

In order to parse the [RDF Turtle format](https://www.w3.org/TR/turtle/), we recommend using [dotNetRDF](http://www.dotnetrdf.org/), a complete library for parsing, managing, querying and writing RDF. See their [documentation on GitHub](https://github.com/dotnetrdf/dotnetrdf/wiki) for examples on how to do this.
