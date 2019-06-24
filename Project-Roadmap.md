## Summary

* [Milestones](https://github.com/fabd/kanji-koohii/milestones) helps to keep track of issues in various categories
- [Refactoring (client-side)](https://github.com/fabd/kanji-koohii/milestone/3) milestone focuses on improving the front-end side


## Roadmap: Refactoring & Performance

### Client-side templating with VueJs

The most impactful refactoring right now is to transition the old php templating to VueJS components.

Without this, it's become really tedious to add features to the Study and Flashcard Review pages. With VueJs components it will be a lot easier to enhance these pages.

In order to pave the way for small SPA-like portions (for example Study page), all VueJS components should be *instanced*. A small bit of Javascript creates an instance of the component. The component is *pre-compiled* as part of the webpack build. This is so we cna eventually use the "runtime" build instead of the "standalone", since all components are pre-compiled.

Someday / maybe, we should **drop the YUI 2 dependency** and remove the YUI bundle from all the pages. Whether it's worth refactoring this code, ... probably not.


## Roadmap: Features

### Vocabulary

The next major area of development is to add vocabulary. This would provide a transition from RTK to words and sentences, and continue to support learners with their textbooks and other material.

* Let user "star" dictionary entries under each Study page
  (thus creating a link between a kanji card and vocab cards)
* "starred" vocab is displayed as example words on corresponding kanji cards
  (note here that a user can pick the same word for different matching kanji)
* "starred" vocab becomes vocab cards in a **separate vocab SRS**

After some time, aggregating user data we can:

* ... sort displayed vocab entries under Study pages by usefulness
* ... suggest new vocab cards that are not currently in user's deck which use known kanji
