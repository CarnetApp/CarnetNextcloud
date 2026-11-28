# Version 0.25.17

Fix nc 35 compatibility thanks to Apfelwurm

# Version 0.25.14

Fix nc33-nc34 compatibility, with help from @tareko @sstefanov and @zentala

# Version 0.25.13

Fix AppInfo deprecated (@presslab-us)

# Version 0.25.3

Fix Nextcloud 28 thanks to Playnary, LucioAlbenga and joshua-schnabel

# Version 0.25.2

Introducing new Markdown Editor 🎉
available for now only as an option in settings, still not complete, but will become the default option in the future
Built with tiptap editor and tiptap-markdown extension from https://github.com/aguingand/tiptap-markdown

Multiple fixes
better packaging for the whole client
Fix encryption on note folder (nextcloud side)

# Version 0.24.0 - 0.24.1

Option to create note as folder (beta for dev)

Fix:
Nextcloud 21
Export all notes (by Yamanq)
Metadata (by hobbsecky)
Search in folder notes

Translations:

Galician (Xosé M)
German (Christien Scholz)
Polish (Przemek Poland)
Spanish (Maira Belmonte)
Chinese (Lurenjia)
Russian (Mac Guffin)
French (Aznörth)

# Version 0.23.7

Loading view when extracting media
Fix todolist when preloading editor

# Version 0.23.5

fix recordings

# Version 0.23.0

Indexing for faster search (please as admin, execute "php occ carnet:cache rebuild")
Export note as HTML
Print note picture
Import Carnet Archive
Faster load for editor (optionnal)
Minified JS
Fix add to recent
Fix note export when using a different nextcloud directory (by Vacy)

Translations:
Farsi (mtashackori)
Hebrew (Raphaël Legouix)
Russian (Mac Guffin)
German (Christian Scholz)
Dutch (Wesley Frikken)
Czech (Leschek)
Spanish (Orestes Sánchez)
Italian (Marco Manieri)

# Version 0.22.1

Fixing an awful mistake when deleting a media

# Version 0.22.0

Better handle right to left languages

Translation:

Raphaël Legouix (Hebrew), Leschek (Czech)

# Version 0.21.0

Translations:
Piotr Jezusek (Polish), Mac Guffin (Russian), Christian Scholz (German), Alberto Cañete (Spanish), Raphaël Legouix (Hebrew)
New Google keep importer (json) compatible with nextcloud
Design improvement based on Xananax suggestions
Display as list
Minimize/maximize todolist in overview
Better Search on Nextcloud


# Version 0.20.0

New black theme
New editor UI
New keywords selector
New note color dialog
Authorize Url with capitalize letters
Fix text resize on firefox
Keep new line in short text

# Version 0.19.0

Direct recording button
Play records from note list
Confirmation before deleting todolist

Premisces to folder note support

Translations:

Ivan Pleva (Slovak), Mac Guffin (Russian), Locness (French), Özcan Oğuz (Turkish), bittorcs (Basque), Leschek (Czech), Izzy (Dutch)

# Version 0.18.7

Todolists:
- floating add item button
- correct scroll when focusing an item
- bigger space to move items

Better cache management

# Version 0.18.5

Start with browser option

# Version 0.18.3

Fixes save bugs + multiple php errors and errors with keywords db

# Version 0.18.0


Ability to remove rating
Async load of notes

Faster when fullscreen (see nextcloud admin settings): don't load nextcloud completely
Faster load of languages
Cache for recent DB (faster load)

Fix heavy databases
Fix metadata of moved notes
Fix audio player with bromite
Fix audio recording with Chrome
Fix audio icon
Fix checkbox with dark theme
Fix save after moving item in todolist
Fix scrollbar in dark theme

Compatibility Nextcloud 17
translations:  Mac Guffin, ButterflyOfFire, Devfreedom, Christian Scholz

# Version 0.17.0

reworked toolbar
reworked color picker
reworked todo-list
better design for large screens
translations:  Mac Guffin, Rafael Yáñez, Ian Beardslee, ButterflyOfFire, Henrik Larsson


# Version 0.16.2

Fix display theme dialog 

Fix settings in owncloud

Languages: Russian (Mac Guffin), Czech (Leschek), Italian (Gianluca De Moro), German (Christian Scholz), Chinese (水货)


# Version 0.16.0

New feature : Reminders

Multilines todolists


UI:

Title bar directly in editor


Languages:

Esperanto (mallabori), Spanish (Rafael Yáñez), Arabic (Butterfly of fire)


# Version 0.15.4

Fix: move note leads to bug in latest

# Version 0.15.0

Re-enabling cache

Sort options

Faster search

Languages: Russian (Alex Sev), Czech (Leschek), Dutch (Heimen Stoffels), Slovak (Ivan Pleva)


# Version 0.14.0

Make website links clickable in editor

Website links available in overview

Custom dates

Unarchive / restore to latest

Langs + : French, Dutch (Heimen Stoffels), German (Christian Scholz)

New Media bar

Fix : keywords in overview


# Version 0.13.0

Cache on server side

Better media management of small screens

Better search (ignoring accents + search amoung keywords)

Rename after 10 secs instead of 2 in editor

Print option 

Cancel load option

Fix:

remove < character

search sentencies

# Version 0.12.1

Fix issue with reverse proxies

# Version 0.12.0

Todo-List (in editor, tools)
Changelog dialog

# Version 0.11.0

New themes
Note Color

# Version 0.10.0

Dark theme

# Version 0.9.0

- Rename inside note editor
- multiple fix
