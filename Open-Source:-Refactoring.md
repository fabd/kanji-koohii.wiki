## Refactoring

Maintaining a website for 11+ years is a continual dance between writing new code, and phasing out old code. Moving things around, renaming things so it is easier to understand, etc.

Here are some approaches I used:

- **Unique identifiers**: In general, always consider how unique enough a style rule, or a constant or a template variable name is. This is EXTREMELY important for refactoring. A variable named "open" would be a nightmare to refactor because grep will throw hundreds of irrelevant matches. So for a local variable it doesn't matter. For a variable used in php templates, this is important as they can be referenced in an action and template (and usually in a rather clumsy and not so obvious way). This is ULTRA important for CSS style rules. Summary: think about how a particular string is unique if you had to grep for it. This helps refactoring down the line.

- **Folders**. Sometimes I create a new folder as a way of phasing out files when working on a major update. Eventually as the old folders empties out (files no longer being referenced after refactoring), it can be cut off. An example is the images folder. "3.0" is the responsive / mobile update with significant changes:

    web/images/1.0
    .../....../2.0
    .../....../3.0
