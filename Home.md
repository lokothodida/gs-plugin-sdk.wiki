# Welcome to the GetSimple Utilities Polyfill Wiki!
The purpose of this project is to provide a library that is:

* portable
* unified
* backward/forward compatible
* well documented

in order to simplify the typical problems that arise during GetSimple plugin development. These problems include (but are not limited to):

* Building data structures for your plugin
* Sanitizing user inputs and avoiding XSS vulnerabilities
* Remaking/copying methods that exist in the core
* Building UI elements consistent with administration panel between versions

This project is called "Polyfill" because ideally these functions will be integrated in the future into the GetSimple core. If/when they do, the methods in this repository will become wrappers for the native functions (thus fulfilling the backward/forward compatible point above).

# Table of Contents
* [Getting Started](Getting Started)
* [API](API)
* [UI API](UI API)
* [Extending the API](Extending the API)
* [Examples](Examples)