## Opening and saving annotations with basic data  

For the following test cases:

* Click on the annotation in the pane on the left
* Check the expected result
* Check if the fields are correctly read (if applicable)
* Change a few fields
* Save and check again

|Test case   |Comment contents | Annotation owner | Annotation type   | PDF location   |Expected result     |
|---|---|---|---|---|---|
|1           |LIDIA annotation | Self             |Normal             | Own library    | Editable           |
|2           |Empty            | Self             |Normal             | Own library    | Editable           |
|3           |Non-LIDIA text   | Self             |Normal             | Own library    | Convertable        |
|2           |Empty            | Self             |In PDF             | Own library    | Import instructions|
|3           |Non-LIDIA text   | Self             |In PDF             | Own library    | Import instructions|
|1           |LIDIA annotation | Self             |Normal             | Group library  | Editable           |
|2           |Empty            | Self             |Normal             | Group library  | Editable           |
|3           |Non-LIDIA text   | Self             |Normal             | Group library  | Convertable        |
|1           |LIDIA annotation | Other            |Normal             | Group library  | Viewable           |
|2           |Empty            | Other            |Normal             | Group library  | Explanation        |
|3           |Non-LIDIA text   | Other            |Normal             | Group library  | Explanation        |
|2           |Empty            | Self             |In PDF             | Group library  | Import instructions|
|3           |Any text         | Self             |In PDF             | Group library  | Import instructions|
|2           |Empty            | Other            |In PDF             | Group library  | Explanation        |
|3           |Any text         | Other            |In PDF             | Group library  | Explanation        |

## Continuation of annotations

## Relations between arguments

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