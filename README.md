# subsumption-specification
Specification of subsumption relations between formal descriptions of RDF data (SPARQL queries, SHACL shapes), and of the algorithms to assess them. It currently defines query-shape subsumption, which the [DCAT shape annotation specification](https://github.com/DiSHACLed/dcat-shape-annotation-specification) uses to discover the datasets and data services of annotated catalogs that are relevant to a given SHACL shape or SPARQL query.

Reference implementation: [query-shape-matching-algorithm](https://github.com/DiSHACLed/query-shape-matching-algorithm).

Extracted, with the DCAT shape annotation specification, from discovery-specification, which they replace and whose original history is kept under the tag [`discovery-specification-final`](https://github.com/DiSHACLed/dcat-shape-annotation-specification/tree/discovery-specification-final) of the renamed repository; the commits that touched this content keep their history here, each with an `Extracted-from:` trailer naming its original commit.
