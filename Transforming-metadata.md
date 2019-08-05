After metadata for an item has been created, the next step is to convert or transfer information from some or all of the fields to the GeoBlacklight schema.  The result of this process is one or more JSON files that will be parsed and indexed by Solr.  These JSON files will serve as the content to be shown in the GeoBlacklight application.

From the above section on authoring metadata, a finished metadata file could look like the following example in ISO 19139 format:



The process of transforming metadata from the above formats to the GeoBlacklight schema involves mapping or “crosswalking” fields from one format to another.


[maybe sample crosswalk table]

Reference to the GBL schema and GBL schema commentary and wiki page.

How do institutions do this?

Most institutions have their own unique set of tools and workflows to perform this transformation.  These workflows may differ depending on the type of item to be referenced.  In most cases, automation of this process is desired although technically, the JSON files could be created manually.

The process, whether automated or manual, typically involves parsing the existing metadata record, extracting the values from selected fields and inserting the value into a new JSON document under the corresponding GeoBlacklight schema field.  In most cases the values can simply be copied over as is, although some additional formatting may be necessary. 

A useful helper for many institutions, whether used alone or within a script, is XSLT or an XSL stylesheet.

XSL files posted somewhere? Found them in archived schema repo do they live anywhere else?  Are they still useful?

Some institutions have shared their scripts or workflows for working with metadata.

NYU Scripts for Metadata Management
Stanford Digital Library - Robots for GIS accessioning, delivery, and discovery


Helpful reminders:

The JSON files in the GeoBlacklight schema do not need to be stored with the data/items they are referencing.
Multiple items can be referenced in a single JSON file.
Some fields will contain the same values for each item (e.g. “Schema Version”)
