Pull requests to this project are very welcome! They are most likely to be merged in if they hew to this project's basic goals, scope and structure:

* It's probably best to log an issue to report a bug or ask how something is meant to be done before jumping in and modifying the code, if only to confirm that there isn't another way to do what you're aiming for
* Multiple small pull requests which aim to solve clearly-stated problems are preferable to large pull requests which make many unrelated changes
* The code for this project is written in CoffeeScript and thereafter compiled to Javascript, so it would be best to submit modifications to the CoffeeScript code rather than to the automatically-generated Javascript (please reach out if you've made some neat modifications to the Javascript and want help 'porting' back up to the CoffeeScript version)
* The aim of this project is to have an extensible core component that fits into a smallish single file, and that depends only on the jQuery and jQueryUI core, so if you want to make changes that depend on other libraries, please submit them as separate 'plugin' files like the Google Chart or D3 renderers
* This is a cross-browser, client-side library with very little (if any) browser-specific shim code, so please do try to submit modifications that work on as many browsers as possible and don't require any server-side components
