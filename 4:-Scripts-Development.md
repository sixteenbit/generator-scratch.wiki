Scratch will concatenate and minify all js files within the `assets/js/src/` directory as well as all Foundation scripts.

### assets/js/src/_theme.js

DOM-based routing based on http://goo.gl/EUTi53 by Paul Irish

Only fires on body classes that match. If a body class contains a dash, replace the dash with an underscore.

### .noConflict()

The routing is enclosed within an anonymous function so that you can always reference jQuery with $, even when in .noConflict() mode.