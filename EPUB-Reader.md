To display EPUBs in a web browser, heliotrope includes [cozy-sun-bear](https://github.com/mlibrary/cozy-sun-bear) as a gem, a JS library that wraps epub.js and provides methods for adding widgets around the display of the EPUB itself (pagination, table of contents, preferences, citation generator, etc.). Modules can be completely custom to the application that is using cozy-sun-bear. For example, in heliotrope we add a module to "close" the viewer and return the reader to the previous page they came from.

## Formatting EPUBs for Optimum Display
See the [Fulcrum Edition specification](https://github.com/mlibrary/heliotrope/wiki/Fulcrum-Edition-1.0-Specification) for EPUBs to learn how to markup and structure your EPUB file.

## Content Fragment Identifier
[Ugh! EPUB CFIs...](https://github.com/mlibrary/cozy-sun-bear/wiki/Ugh!-EPUB-CFIs...)


