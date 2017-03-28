## Coding Style

### Syntax

***Php syntax*** uses symfony 1.x standard: 2 spaces for tabs (no tabs).

Don't add a php closing tag `?>` at end of view templates.


### Prefer unique identifiers
In general, always consider how unique enough a style rule, or a constant or a template variable name is. This is extremely helpful for refactoring. This website started 11 years ago. In order to keep things in a maintainable state, refactoring is very common. Using **unique identifiers** helps a lot to find your way around code with tools like grep, as well as do search and replace operations.

For identifiers that are referred in multiple files think about how a particular string is unique if you had to grep for it. This helps refactoring down the line.

In **stylesheets** sometimes you'll find I use a `k_` or `k-` prefix. This creates more unique identifiers *but also* helps to avoid collision with style rules in frameworks like Bootstrap. Almost every generic id like "box" or "panel" is bound to collide with other rules, so prefix are useful.

### Folder structure
Sometimes I create a new folder as a way of phasing out files when working on a major update. Eventually as the old folders empties out (files no longer being referenced after refactoring), it can be cut off. An example is the images folder. "3.0" is the responsive / mobile update with significant changes:
```
web/images/1.0
.../....../2.0
.../....../3.0
```

## Documentation

There is no throrough phpdoc style documenation but it is always a good idea to at least document the `@return` values.

Try to maintain a super brief method signature doc at the top of the file for classes and database peers. See for example [ReviewsPeer](https://github.com/fabd/kanji-koohii/blob/master/lib/peer/ReviewsPeer.php). 

This helps to get a quick overview of the functionality in the class. It works as a cheatsheet. It also helps to navigate the file: in VIM for example if you put cursor on a method name and press "*" it will search for that term, and often times jump to the method declaration.
