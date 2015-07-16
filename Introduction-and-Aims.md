# Introduction

Plugins are the livelihood of the GetSimple CMS. They allow a solid core piece of software to be extended with new and exciting functionality. They allow GetSimple users to pick and choose which features they would like to have available on their installation and tailor the CMS to their needs with minimal coding experience.

Plugin development, on the other hand, is a bit of a battleground. There has never been a strong set of guidelines on building non-trivial plugins. Seemingly simple questions such as "how do I save data for my plugin?" have very little explanation on the wiki, and as a result, there is no agreed upon standard for implementing crucial plugin functionality.

Talented developers seem to have built their own working elegant solutions, but as these plugins continue to grow in complexity (and as the plugin ecosystem expands), there are still a number of unanswered questions and problems for the GetSimple plugin developer:

* What is a sensible way of structuring my plugin?
* How can I make the codebase manageable and easy to understand for future developers?
* How do I build and modify data structures for my plugin?
* How can I manage user input for my plugin in a way that doesn't expose a GetSimple installation to XSS risks?
* What happens if the GetSimple admin panel makes changes to its admin UI in the future?
* How best can I design a plugin that provides custom front-end pages?
* How do I ensure that the plugin is internationalization (i18n) friendly?
* How can I avoid my plugin breaking with other plugins installed, or breaking other plugins?

All of these questions are important, and they require good answers if we want plugin development to be more penetrable. After all, if the CMS is supposed to be simple, shouldn't development for it be, too?

# Aims

This repository is a software development kit (SDK) whose purpose is to help answer the above questions, and more. The SDK has the following specification:

* The SDK must present a well-structured, easy to understand, but non-trivial plugin that serves as a solid template for future plugins
* Plugin development with the SDK should be simple, without sacrificing functionality
* Plugin developers should be abstracted away from the nitty-gritty of common development problems
  * Useful functions in the GetSimple core should be made available to developers in some fashion
  * Creating/modifying data structures should be simple and safe (i.e. the functions that realize do this should have XSS fixes built into them; ideally these functions should be in the core where possible)
  * Building UI elements that are compatible with the GetSimple installation should be abstracted away into some kind of templating system
* Developers with existing plugins should be able to benefit from the utility class(es) in the SDK, without having to completely rewrite their plugins
* Gaps in functionality between PHP 5.2 and later versions that are useful (e.g. anonymous functions) should have a reasonable polyfill, so that plugin development isn't restricted too heavily by supporting PHP 5.2