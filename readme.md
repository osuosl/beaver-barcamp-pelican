# Beaver Barcamp Site
Version 2.0 built with Zurb Foundation and Pelican Static Site Generator. See
it live at [beaverbarcamp.org][1]

[1]: http://beaverbarcamp.org

### Compiling CSS

The CSS is built with [Dart Sass](https://sass-lang.com/dart-sass/) through npm,
which needs Node.js 20.19.0 or newer. To install sass, run:

	npm install

Then, to actually run the script to compile the sass, run:

	npm run-script build-css

Sass prints deprecation warnings from the vendored Foundation 5 SCSS. These are
expected.
