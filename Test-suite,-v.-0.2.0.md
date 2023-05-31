## Opening and saving annotations with basic data  

For the following test cases:

* Click on the annotation in the pane on the left
* Check the expected result
* Check if the fields are correctly read (if applicable)
* Change a few fields (if applicable)
* Save and check again (if applicable)

|Test case   |Comment contents | Annotation owner | Annotation type   | PDF location   |Expected result     |
|---|---|---|---|---|---|
|1           |LIDIA annotation | Self             |Normal             | Own library    | Editable           |
|2           |Empty            | Self             |Normal             | Own library    | Editable           |
|3           |Non-LIDIA text   | Self             |Normal             | Own library    | Convertable        |
|4           |Empty            | Self             |In PDF             | Own library    | Import instructions|
|5           |Non-LIDIA text   | Self             |In PDF             | Own library    | Import instructions|
|6           |LIDIA annotation | Self             |Normal             | Group library  | Editable           |
|7           |Empty            | Self             |Normal             | Group library  | Editable           |
|8           |Non-LIDIA text   | Self             |Normal             | Group library  | Convertable        |
|9           |LIDIA annotation | Other            |Normal             | Group library  | Viewable           |
|10          |Empty            | Other            |Normal             | Group library  | Explanation        |
|11          |Non-LIDIA text   | Other            |Normal             | Group library  | Explanation        |
|12          |Empty            | Self             |In PDF             | Group library  | Import instructions|
|13          |Any text         | Self             |In PDF             | Group library  | Import instructions|
|14          |Empty            | Other            |In PDF             | Group library  | Explanation        |
|15          |Any text         | Other            |In PDF             | Group library  | Explanation        |

## Continuation of annotations

Marking an annotation as a continuation:
* Verify that this option is enabled if (and only if) it is not the first annotation of the document
* Verify that a warning message is shown if (and only if) data has already been entered in the form:
  * In case of a new annotation, with data that has just been entered by the user
  * In case of an existing annotation
* Verify that no data is saved, except the fact that the annotation is continued
* Verify that the contents of the previous annotation are shown when the continuation box is checked

Note: at the moment the behaviour on deletion of an annotation that is continued is undefined; see issue #44.

## Relations between arguments

Make sure that all eligible annotations (and only those) can be selected:

Verify visibility of:
* User's own LIDIA annotation in the same document
* User's own LIDIA annotation in different documents in the same library
* Somebody else's LIDIA annotation in the same document
* Somebody else's LIDIA annotation in different documents in the same library
* A LIDIA annotation in the same document with a parent item that has no title

Verify invisibility of:
* An empty Zotero annotation in the same document
* A non-LIDIA non-empty Zotero annotation in the same document
* A PDF annotation in the same document
* A LIDIA annotation in a different library
* A continuation LIDIA annotation

Also:
* Verify that the link between two annotations remains intact after moving both annotations from 
* Remove an annotation that is linked to from the library and open the annotation that links to it, and verify that the field has become empty

## Shutdown, reloading and upgrading

Deactivate the extension, and:

* Verify that no errors occur
* Verify that the LIDIA tab is not shown anymore in the PDF reader
* Verify that selecting annotations works normally and that no LIDIA

Activate the extension again, and:

* Verify that no errors occur
* Verify that the LIDIA tab is shown again
* Verify that selecting LIDIA annotations works correctly

Install an older version of the extension using an XPI file with a patched `install.rdf`/`manifest.json` file pointing at a pre-release `updates.json` file, and:

* Verify that it updates automatically

## Platform independency

For each supported platform of Zotero Desktop (Windows, Linux, Mac):

* Verify that the extension opens and generally works
* Verify that there are no filesystem problems by checking if the list of lexicon terms is present