## Coding Style

### Syntax

***Php syntax*** uses symfony 1.x standard: 2 spaces for tabs (no tabs).

Don't add a php closing tag `?>` at end of view templates.


### Prefer unique identifiers
In general, always consider how unique enough a style rule, or a constant or a template variable name is. This is extremely helpful for refactoring. This website started 11 years ago. In order to keep things in a maintainable state, refactoring is very common. Using **unique identifiers** helps a lot to find your way around code with tools like grep, as well as do search and replace operations.

A variable named "open" would be a nightmare to refactor because grep will throw hundreds of irrelevant matches. So for a local variable it doesn't matter. For a variable used in php templates, this is important as they can be referenced in an action and template (and usually in a rather clumsy and not so obvious way). This is ULTRA important for CSS style rules. Summary: think about how a particular string is unique if you had to grep for it. This helps refactoring down the line.

### Folder structure
Sometimes I create a new folder as a way of phasing out files when working on a major update. Eventually as the old folders empties out (files no longer being referenced after refactoring), it can be cut off. An example is the images folder. "3.0" is the responsive / mobile update with significant changes:
```
web/images/1.0
.../....../2.0
.../....../3.0
```

