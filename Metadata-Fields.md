Most object's metadata fields in Heliotrope are mapped to a RDF predicate, have a set cardinality, and data type. This page provides a space to document this information for each object type in the repository.

The mappings are currently in-flux but documented in a [Google Spreadsheet](https://docs.google.com/spreadsheets/d/1Xzod0SL-Dev1Bh5TklU0OuvSsQhErfG_huDP3dpLcPo/edit?usp=sharing). Each object's mappings are confined to their own sheet tab (toggle a different sheet with the tabs in the bottom of the page).

See [heliotrope/lib/metadata_fields.rb](heliotrope/lib/metadata_fields.rb) for metadata fields used by the importer

The following table maybe out of date but you may find useful.

Metadata | Object | RDF | Field | Required | Multi | Value | Comment
--- | --- | --- | --- | --- | --- | --- | ---
alt_text | file_set | ::RDF::Vocab::SCHEMA.accessibilityFeature | Alternative Text | true | yes | string | [HTML alt Attribute](https://www.w3schools.com/tags/att_alt.asp)
doi | universal | ::RDF::Vocab::Identifiers.doi | DOI | | | 10.NNNN.N/*identifier* | [Digital Object Identifier](https://en.wikipedia.org/wiki/Digital_object_identifier)
hdl | universal | ::RDF::Vocab::Identifiers.hdl | Handle | | | 2027/fulcrum.*noid* | [Handle System](https://en.wikipedia.org/wiki/Handle_System)
identifier | universal | ::RDF::Vocab::DC.identifier | Legacy ID | | yes | string | Legacy Identifier(s) where type is determined by regular expression matching
title | universal | ::RDF::Vocab::DC.title | Title | true | yes | string | Title of Resource



