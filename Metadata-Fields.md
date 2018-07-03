Most object's metadata fields in Heliotrope are mapped to a RDF predicate, have a set cardinality, and data type. This page provides a space to document this information for each object type in the repository.

The mappings are currently in-flux but documented in a [Google Spreadsheet](https://docs.google.com/spreadsheets/d/1Xzod0SL-Dev1Bh5TklU0OuvSsQhErfG_huDP3dpLcPo/edit?usp=sharing). Each object's mappings are confined to their own sheet tab (toggle a different sheet with the tabs in the bottom of the page).

See [heliotrope/lib/metadata_fields.rb](https://github.com/mlibrary/heliotrope/blob/master/lib/metadata_fields.rb) for metadata fields used by the importer

The following table maybe out-of-date but you may find useful.

Metadata | Object | Field | Required | Multi | Value | Comment | RDF Predicate
--- | --- | --- | --- | --- | --- | --- | ---
alt_text | file_set | Alternative Text | true | yes | string | [HTML alt Attribute](https://www.w3schools.com/tags/att_alt.asp) | ::RDF::Vocab::SCHEMA.accessibilityFeature
doi | universal | DOI | | | 10.NNNN/*identifier* where NNNN >= 1000 | [Digital Object Identifier](https://en.wikipedia.org/wiki/Digital_object_identifier) | ::RDF::Vocab::Identifiers.doi
external_resource_url | file_set | External Resource URL | | | URI | URL of external resource which is mutually exclusive with original file | ::RDF::Vocab::Identifiers.uri
hdl | universal | Handle | | | 2027/fulcrum.*noid* | [Handle System](https://en.wikipedia.org/wiki/Handle_System) | ::RDF::Vocab::Identifiers.hdl
identifier | universal | Legacy ID | | yes | string | Legacy Identifier(s) where type is determined by regular expression matching | ::RDF::Vocab::DC.identifier
series | monograph | Series | | yes_split | | | ::RDF::Vocab::DCMIType.Collection
title | universal | Title | true | yes | string | Title of Resource | ::RDF::Vocab::DC.title
