The directory structure of this project is split mostly along the lines of which process code will end up running in. This should serve as a warning flag should you attempt to require a module from a different directory, while it will work you may not get back the singleton instance you expect.

# Build and support files.

The root directory contains various configuration files for Babel, ESLint, CI and the package.json which references all of the node modules required for building. It also contains the Gulp scripts.

# src directory

The source directory contains all of the application code that we expect to ship. Much of it needs to be preprocessed in some way after which it will end up in the top-level app directory. It contains a package.json to reference node modules required during runtime by the application code.

## main

Code in the main directory runs in Electron's top main process and is used to start the application. It may also run background services even in the absence of visible windows.

## ui

Code run in top-level windows lives in the ui directory. The shared directory includes modules shared by UI and every other directory is a different kind of top-level window that can be opened. The UI code is webpacked.

## content

Contains code that runs in a web process inside a <webview> tag. The preload directory includes code that can use node modules and is referenced by the preload attribute on the webview. The shared directory includes modules shared between in-content pages. Other directory include in-content pages the code of which will be webpacked.

## libs

Contains code from external sources that can be used in other pieces of the UI. We may want to split this into the above directories. or switch to using npm modules for this.

# app directory

After preprocessing all application code is runnable from the app directory. JS code is either processed by babel directly or webpacked to here. Other files are symlinked.

# Why two package.json files?

There needs to be a split between node packages that must ship with the application and node packages that are required to develop, build and run the application. While npm does offer a split with the dependencies/devDependencies fields in package.json it is far from trivial to go from this to the set of files in node_modules that must ship with the app.

Instead we put the packages that must ship with the application into src/package.json so they are installed to src/node_modules which can be included wholesale in the release.

# Why Babel?

Modern JS is beautiful to use but the version of V8 that ships with Electron isn't quite as advanced as we want. Babel has been configured to transpile only the minimal set of changes needed to bring the current Node version up to current ES specs.

# Why Webpack?

For content UI pages webpack allows us to make use of node modules directly using require. Webpack bundles all of the dependencies up into a single file. This could get costly if many UI pages use the same modules though.

For the main UI webpack isn't strictly necessary but may allow us to perform some optimisations in the future.
