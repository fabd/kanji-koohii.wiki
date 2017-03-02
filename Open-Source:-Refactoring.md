## Refactoring

Maintaining a website for 11+ years is a continual dance between writing new code, and phasing out old code. Moving things around, renaming things so it is easier to understand, etc.

Here are some approaches I used:

- In general, always consider how unique enough a style rule, or a constant or a template variable name is. This is EXTREMELY important for refactoring. A variable named `$open`would be a nightmare to refactor because grep will throw hundreds of irrelevant matches. So for a local variable it doesn't matter. For a varibale used in php templates, this is important as they can be referenced in an action and template (and usually in a rather clumsy and not so obvious way). This is ULTRA important for CSS style rules. Which is why sometimes I over-specify rules like `#some-id .class-name`. Maybe `.class-name` is enough and maybe overspecifying will cost 1 millisecond more. I don't care. Being able to find one's way around the code is **EXTREMELY IMPORTANT**. Did I emphasize this enough? In other words: always think about how a particular string is unique if you had to grep for it.

- In general I don't care for using rules or conventions to the T. Best use your judgement. Often times I like to write CSS rules in a single line, because it makes blocks of related styles much easier to see and move around, and it makes the cascade more apparent (when aligning declarations). Sometimes I'll break down a style rule in multiple lines so I can group them in logical blocks (eg. display, colors , font & text styling, etc), or while I'm working on it.

- About CSS writing style: Disclaimer: I don't like "standard" CSS style with one property per line. It's dumb, since 80% of your editor is empty, and it creates files that are so long that it's very hard to get a feel for different sections of the stylesheet as you move around. Not to mention it's not difficult to read properties put on one line with syntax highlighting (as long as there aren't too many properties, complex rules can be broken into multiple lines). So in general, if you can fit a CSS rule in a line of 80-100 characters, keep it in a line. It's much easier to scan the overal structure and find one's way around a stylesheet that way.

- **Folders**. Sometimes I create a new folder as a way of phasing out files when working on a major update. Eventually as the old folders empties out (files no longer being referenced after refactoring), it can be cut off. An example is the images folder. "3.0" is the responsive / mobile update with significant changes:
`
```
    web/images/1.0
    .../....../2.0
    .../....../3.0
```