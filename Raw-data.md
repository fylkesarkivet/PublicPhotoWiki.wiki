# Raw data

Photo metadata from our [web archive](https://foto.fylkesarkivet.no/) is publicly available as [raw data](https://en.wikipedia.org/wiki/Raw_data). It is available as open [linked data](https://en.wikipedia.org/wiki/Linked_data) in the format of [RDF Turtle](https://www.w3.org/TR/turtle/).

## Permanent identifier

Each photo (thing/resource) has a permanent identifier that is globally unique. It comes in the form of an [Internationalized Resource Identifier (IRI)](https://en.wikipedia.org/wiki/Internationalized_Resource_Identifier). The permanent identifier makes it possible to link to our photos from any system.

Photo example:
```
https://resource.fylkesarkivet.no/photo/b11f3a42-d44d-445a-bb20-3ff8d7285c2c#
```

Person name example:
```
https://resource.fylkesarkivet.no/person-name/a60ae3fc-9fa2-4626-944e-240828e3067f-NameOfPersonInPhoto-117994#
```

### Permanent identifier link redirect

Any request to a permanent photo identifier will redirect to our publicly available presentation page for the photo, unless the request ask for "Content-Type", "text/turtle", in the header.

“Content-Type: text/turtle” requests will redirect to the public available metadata we have about the photo. 

Photo example:
```
https://photo-raw-data.fylkesarkivet.no/photo/rdf-turtle/b11f3a42-d44d-445a-bb20-3ff8d7285c2c
```

Person name example:
```
https://photo-raw-data.fylkesarkivet.no/person-name/rdf-turtle/a60ae3fc-9fa2-4626-944e-240828e3067f-NameOfPersonInPhoto-117994
```

## Thing lists

### Photos

This resource list all photos in the web archive:

```
https://photo-raw-data.fylkesarkivet.no/photo/rdf-turtle/version-code-graph
```

### Person names

This resource list all name of persons in the web archive:

```
https://photo-raw-data.fylkesarkivet.no/person-name/rdf-turtle/version-code-graph
```

At the date of 2019-03-08, this resource will return a graph containing 1 235 547 RDF triples (about 255 MB). This will probably crash a normal web browser, so use something else to download it.


### Version code

Each identifier comes with a metadata version code. It changes when metadata about the thing have changed in our web archive.

Photo example:
```
<https://resource.fylkesarkivet.no/photo/b11f3a42-d44d-445a-bb20-3ff8d7285c2c#> <https://ontology.fylkesarkivet.no/photo#DataVersion> "AAAAAAAAB9E=".
```

Person name example:
```
<https://resource.fylkesarkivet.no/person-name/a60ae3fc-9fa2-4626-944e-240828e3067f-NameOfPersonInPhoto-117994#> <https://ontology.fylkesarkivet.no/person-name#DataVersion> "2019-03-06"^^<http://www.w3.org/2001/XMLSchema#date>.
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
* TODO: Reestablish data stream to [Europeana Collections (europeana.eu)](https://www.europeana.eu/portal/en)