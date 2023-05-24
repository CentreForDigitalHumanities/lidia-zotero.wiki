## Opening and saving annotations with basic data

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