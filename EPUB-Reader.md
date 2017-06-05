To display EPUBs in the web browser, heliotrope includes the cozy-sun-bear project as a gem, a JS library that wraps epub.js and provides methods for adding modules that wrap around the display of the EPUB (pagination, table of contents, preferences, etc.). Modules can be completely custom to the application that is using cozy-sun-bear. For example, in heliotrope we add a module to "close" the viewer and return the reader to the previous page they came from.



