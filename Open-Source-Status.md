## Todos

General roadmap
- [Roadmap](https://github.com/fabd/kanji-koohii/issues/54)

Steps to phase out the old YUI 2 based Javascript & DOM Manipulation, in favor of VueJS / ES6.
- [Refactoring (client-side)](https://github.com/fabd/kanji-koohii/milestone/3)

## Overview of the refactoring goals and considerations

* a lot of php templates need to move to the front end via VueJS components, in time this could enable to use a SPA approach in some sub sections of the site (the Study pages being the top candidate)
* cleaning up a lot of old CSS that is obsolete (the way I write CSS the rules tend to be grouped in a component mindset even when there is no php/Javascript component behind it, so it's not too difficut to phase out large blocks of CSS)
* creating a custom build of Bootstrap (we DONT want to use all of Bootstrap, most of it is simple enough that the styles can be packaged with a Vue component, aiming for minimum dependencies)

Recent updates that came with the mobile/responsive update Jan 26th 2017 ([blog post](http://kanji.koohii.com/news/id/291)):

* implemented a webpack 2 build with Babel transpiling
* using ES2015 (not possible in old code, which uses YUI 2 and is compiled separately)
* start using node modules
* include VueJS 2 on all pages, start using Vue components (ie. mobile nav and the SRS bar chart)


## History

Here I will describe some of the challenges I have with the code base (briefly):

- started in 2006 learning php and web development with barebones footer / header includes...
- refactored to a lightweight / minimal version of symfony 1 while learning MVC
- several years later finally transitioned to the real symfony 1.x framework (at that point using symfony 2 would be a full rewrite)

However still lots of legacy code such as:

- a custom / lightweight MySQL interface modelled after Zend Db (could realistically be refactored to the real Zend Db which was the idea originally, as I modelled the API very close to it). Thus it is fairly secure AFAIK due to proper escaping everything by programmatically building queries etc. However it's not using symfony's built in ORM's and therefore makes it difficult to just add in ready made plugins for symfony
- 90% of the front end was written around 2008-2010 when I was quite proficient with OO Javascript, however since then Javascript has exploded.. and a lot of the YUI 2 code would be so much easier to do nowadays with Vue JS
