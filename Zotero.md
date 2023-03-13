# Reference management software
* EndNote - commercial, no LaTex
* Mendeley - works only a little with LaTex
* JabRef - works with LaTex, can be used to convert between bibliography formats, works a little with browsers, no Word support
* Zotero, Zotero connector - works with LaTex, inside browsers, online or offline

# Zotero
1. Register here https://www.zotero.org/
2. Donload zotero installer for your OS (Linux (check repository first), Windows, MacOS).
3. Install plugins for desktop zotero: https://www.zotero.org/support/plugins
* Plugin: Better BibTex: export/import BibTex files
* Zotfile plugin http://zotfile.com/#how-to-install--set-up-zotfile
* Plugins for Word, Libreoffice, Google docs...
4. Install browser connector https://www.zotero.org/download/connectors (Firefox, Chrome, Opera (Chrome plugins work for Opera), Edge plugins)

## Zotero desktop program

Can login to your zotero profile.

Many of Zotero's features can be customized via the Zotero preferences window. Open the preferences by clicking “Edit → Preferences” (Windows/Linux) or “Zotero → Preferences” (Mac). You can also press Ctrl/Cmd-,.

It has your library and you can create article collections. Can change article metadata information (authors, title etc).

Can read articles directly in zotero and add comments. After you close zotero it will remember what you were reading for the next time.

If you drag a pdf file from some folder to zotero window it is able to read it and add to a collection.

There is auto sync or manual sync button.

Can import, export a bibtex file.
Export unicode as plain-text latex commands - ensure checked.
Configuration: Export: Item format: Better BibTex

Find available pdfs: find the articles on different sites from your bibliography.

Drag and drop files from disk to a collection on zotero and it tries to add appropriate bib entries.

Search window: in title, authors, anotation, file contents - at the same time in all db files.

One article can be included to multiple collections. Article duplicates can be removed by zotero.

### Bibtex
Config: Citation: citation styles
Right click on a collection - Create bibliography from collection
\nocite{*} - show in references all items from a bibliography database (to see db contents)
https://www.doi2bib.org/ - give us a DOI and we will do our best to get you the BibTeX entry

## Zotero browser extensions
On the browser top line the extension adds a pictogram, when you read an article you can click on it and save the article to some of your collections. It is able to extract needed doi infromation. Zotero desktop program should be running while reading from browser.
https://www.zotero.org/support/adding_items_to_zotero

## Zotero storage
There is 2 types of data: the article files themselves (e.g. pdfs) and metadata about these files (collection information, article metadata, comments).
Without registration all data is stored on a local computer. After registration metadata can be stored also on zotero servers for free using regular synchronizations. Zotero provides limited free article storage which is not enough.

Zotero storage:
* synchronize your db between different devices https://www.zotero.org/support/sync
** data sync - free (bibliography sync without pdfs) - unlimited
** file sync (e.g. pdf articles sync) -  300 MB limit of free Zotero Storage ( https://www.zotero.org/support/sync#file_syncing)

What is saved on zotero servers can be accessible from multiple computers you have.

Zotero will need locations where to store its data on your computer, in preferences.

Disable file sync in preferences to use it for free (especially if you use it alone on 1 computer only), or sync links as described here (Alternative Syncing Solutions, more complicated) https://www.zotero.org/support/sync#file_syncing
- auto or manual sync
- can set different file sync preferences for you and for your groups

As an alternative use Google drive instead of zotero storage: https://medium.com/@hasal98fernando/use-google-drive-to-store-pdfs-with-zotero-in-3-steps-c36135d53f86 . The idea is to choose the same folder for zotero data storage and google drive folder local storage and disable file sync to zotero servers. On windows google drive storage is free but on linux I was using rclone.

## Zotero groups
Allow multiple people to share the same collection. Storage can be more complicated but can store only metadata and let zotero find the files using the metadata for every participant.
Zotero groups: https://www.zotero.org/groups
