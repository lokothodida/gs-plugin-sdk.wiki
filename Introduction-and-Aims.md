# Introduction

Plugins are the livelihood of the GetSimple CMS. They allow a solid piece of software to be extended with new and exciting functionality. GetSimple users are able to pick and choose which features they would like to have available on their installation and thus tailor the CMS to their needs with minimal coding experience.

Plugin development, on the other hand, is a bit of a battleground. There has never been a strong set of guidelines on building non-trivial plugins. Seemingly simple questions such as "how do I save data?" have little-to-no explanation on the wiki. There are no UI guidelines or API of the available styling classes, meaning that building UI elements comes down to copying the raw HTML from other areas of the administration panel. As a result, there is no agreed upon standard for implementing crucial plugin functionality.

Talented developers seem to have built their own working solutions, but as these plugins continue to grow in complexity (and as the plugin ecosystem expands), there are still a number of unanswered questions and problems for the GetSimple plugin author:

* What is a sensible way of structuring my plugin as it grows?
* How can I make the codebase manageable and easy to understand for future developers?
* How do I build and modify, and sanely manage data structures for my plugin?
* How can I manage user input for my plugin in a way that doesn't expose a GetSimple installation to XSS risks?
* What happens if the GetSimple admin panel makes changes to its admin UI in the future?
* How best can I design a plugin that provides custom front-end pages?
* How do I ensure that the plugin is internationalization (i18n) friendly?
* How can I ensure that my plugin plays nicely with other plugins installed?

All of these questions are important, and they require good answers if we want plugin development to be more penetrable. After all, if the CMS is supposed to be simple, shouldn't development for it also be?

# Aims

This repository is a software development kit (SDK) whose purpose is to help answer the above questions, and more. The SDK has the following specification:

* The SDK must present a well-structured, easy to understand, but non-trivial plugin that serves as a solid template for future plugins
* Plugin development with the SDK should be simple, without being rigid, or brittle, or sacrificing functionality
* Plugin developers should be abstracted away from the nastier side of common development problems
  * Useful functions in the GetSimple core should be made available to developers in some fashion
  * Creating/modifying data structures should be simple and safe (i.e. the functions that realize do this should have XSS fixes built into them; ideally these functions should be in the core where possible)
  * Building admin UI elements should be abstracted away into some kind of templating system
* Developers with existing plugins should be able to benefit from the class files in the SDK, without having to completely rewrite their plugins (ideally they should be able to just drop the important class files into their project and use them)
* Gaps in functionality between PHP 5.2 and later versions that are useful (e.g. anonymous functions) should have a reasonable polyfill, so that plugin development isn't shackled by supporting PHP 5.2