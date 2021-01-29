
# Welcome to the toolbox_ext_mozilla wiki!

## Toolbar extension
This is one more extension creation exercise for Mozilla Firefox ! 
This may be used as template !

## Objectives/Purposes
Educational et utilities

## Tools/Outils
From scratch Mind and mozilla hacks docs
Visual Studio Code 1.52.1
Firefox Browser tools Mozilla 84.0.1 (64 bits)

### Arbo
* html front (1 nav + 3 blocs)
  * nav
  * page
  * info
  * tests
  * js
    * toobox.js (this call ../js/main.js)
* js
  * if_you_open_toolbox_github_page.js
 (this is called from nanifest.json if on github page. Is this what is called a background script ??)
  * main.js (Is this what is called a background script ??)
* settings (storage data controller settings)
  * options.html (front's setting html page for Firefox settings options)
  * options.js (js controller staring data)
* make_clean_one.bat (make clean extension folder of the git repository)
* manifest.json (as usual)


### front todo
* need an bookmarks list stored in toobox.js for index front page
  - [1] apparently ok
  * todo next : store this in browser.storage.sync to add bookmarks editable (or not) easyle with firefox setting page
  - [ ] apparently ok
* need an info page for information daily updates ?
* need an option page for profile settings
* need an option page for extensions accessible settings

### back  todo
* need storage app
* need more practice
* more documentation

background
* i need to get the point on how to manage scopes from background js to fronts and tabs !!
