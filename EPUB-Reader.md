To display EPUBs in a web browser, heliotrope includes [cozy-sun-bear](https://github.com/mlibrary/cozy-sun-bear) as a gem, a JS library that wraps epub.js and provides methods for adding widgets around the display of the EPUB itself (pagination, table of contents, preferences, citation generator, etc.). Modules can be completely custom to the application that is using cozy-sun-bear. For example, in heliotrope we add a module to "close" the viewer and return the reader to the previous page they came from.

## Formatting EPUBs for Optimum Display
See the [Fulcrum Edition specification](https://github.com/mlibrary/heliotrope/wiki/Fulcrum-Edition-1.0-Specification) for EPUBs to learn how to markup and structure your EPUB file.

## Changing the Mime Type of EPUB file
Some EPUBs uploaded have a Mime Type of `application/zip`, causing heliotrope to not recognize the file as an EPUB. A temporary fix is to manually change the recorded Mime Type of the uploaded file in the rails console. After firing up a rails console, do the following:

```
// set fileset id of the EPUB file
f = FileSet.find('4b29b6139')
f.original_file.mime_type = "application/epub+zip"
f.original_file.save!
f.save!
// re-index monograph id
Monograph.find('x633f129g').update_index // monograph id
```




