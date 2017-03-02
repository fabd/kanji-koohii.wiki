## Refactoring

Maintaining a website for 11+ years is a continual dance between writing new code, and phasing out old code. Moving things around, renaming things so it is easier to understand, etc.

Here are some approaches I used:

- **Unique identifiers**: In general, always consider how unique enough a style rule, or a constant or a template variable name is. This is EXTREMELY important for refactoring. A variable named "open" would be a nightmare to refactor because grep will throw hundreds of irrelevant matches. So for a local variable it doesn't matter. For a variable used in php templates, this is important as they can be referenced in an action and template (and usually in a rather clumsy and not so obvious way). This is ULTRA important for CSS style rules. Which is why sometimes I over-specify rules like `#some-id .class-name`. Maybe `.class-name` is enough and maybe over-specifying will cost 1 millisecond more. Being able to find one's way around the code and keep the code maintainable is even more important. Did I emphasize this enough? In other words: always think about how a particular string is unique if you had to grep for it. This helps refactoring down the line.

- **Compact CSS formatting**: Often times I like to write CSS rules in a single line, because it makes blocks of related styles much easier to see and move around, and it makes the cascade more apparent (when aligning declarations). Sometimes I'll break down a style rule in multiple lines so I can group them in logical blocks (eg. display, colors , font & text styling, etc), or while I'm working on it. Rules and conventions are great but I don't use them religiously. Best use your judgment.<br>
<br>
The main issue I have with "one property per line" CSS is that it creates files that are ten times longer than they need to be and as a result it's very hard to get a feel for the major areas of a stylesheet and also to see the connection between different rules. It's not difficult to read properties put on one line with syntax highlighting (as long as there aren't too many properties, complex rules can be broken into multiple lines).

- **Folders**. Sometimes I create a new folder as a way of phasing out files when working on a major update. Eventually as the old folders empties out (files no longer being referenced after refactoring), it can be cut off. An example is the images folder. "3.0" is the responsive / mobile update with significant changes:
`
```
    web/images/1.0
    .../....../2.0
    .../....../3.0
```