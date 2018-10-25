# Raw data

Photo metadata from our [web archive](https://foto.fylkesarkivet.no/) is publically available as [raw data](https://en.wikipedia.org/wiki/Raw_data). It is available as open [linked data](https://en.wikipedia.org/wiki/Linked_data) in the format of [RDF Turtle](https://www.w3.org/TR/turtle/).

## Permanent identifier

Each photo (thing/resource) has a permanent identifier that is globally unique. It comes in the form of an [Internationalized Resource Identifier (IRI)](https://en.wikipedia.org/wiki/Internationalized_Resource_Identifier). The permanent identifier makes it possible to link to our photos from any system.

Example:

```
https://resource.fylkesarkivet.no/photo/b11f3a42-d44d-445a-bb20-3ff8d7285c2c#
```

### Permanent identifier link redirect

Any request to a permanent photo identifier will redirect to our publicly available presentation page for the photo, unless the request ask for "Content-Type", "text/turtle", in the header.

“Content-Type: text/turtle” requests will redirect to the public available metadata we have about the photo. Example:

```
https://photo-raw-data.fylkesarkivet.no/photo/rdf-turtle/b11f3a42-d44d-445a-bb20-3ff8d7285c2c
```

## Photo list

This resource list all photos in the web archive:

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

## Data set profiles

This data set is published trough these profiles:

* [This publicly available GitHub wiki document](https://github.com/fylkesarkivet/PublicPhotoWiki/wiki/Raw-data)
* [Åpne offentlige data i Norge (data.norge.no)](https://data.norge.no/data/sogn-og-fjordane-fylkeskommune/metadata-om-foto-fr%C3%A5-fylkesarkivet-i-sogn-og-fjordane)
* [Felles datakatalog (fellesdatakatalog.brreg.no)](https://fellesdatakatalog.brreg.no/datasets/8337cb79-5817-4d7d-8df1-e81a972d7031)

## Data set included in services

This data set is presented as content through these services:

* [Webarkivet for foto](https://foto.fylkesarkivet.no/)
* [Skulen min](http://www.skulenmin.no/)
* TODO: Reestablish data stream to [Norvegiana by Kulturrådet / Art Council Norway (data.norvegiana.no)](http://data.norvegiana.no/)
* TODO: Reestablish data stream to [Europeana Collections (europeana.eu)](https://www.europeana.eu/portal/en)