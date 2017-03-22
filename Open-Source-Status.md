## Todos

- [Roadmap](https://github.com/fabd/kanji-koohii/issues/54) (focuses on refactoring)
- [Refactoring (client-side)](https://github.com/fabd/kanji-koohii/milestone/3) milestone focuses on improving the front-end side

## Overview of the refactoring goals and considerations

* a lot of php templates need to move to the front end via VueJS components, in time this could enable to use a SPA approach in some sub sections of the site (the Study pages being the top candidate)
* cleaning up a lot of old CSS that is obsolete (the way I write CSS the rules tend to be grouped in a component mindset even when there is no php/Javascript component behind it, so it's not too difficut to phase out large blocks of CSS)

Recent updates that came with the mobile/responsive update Jan 26th 2017 ([blog post](http://kanji.koohii.com/news/id/291)):

* implemented a webpack 2 build with Babel transpiling
* using ES2015 (not possible in old code, which uses YUI 2 and is compiled separately)
* using npm
* include VueJS 2 on all pages, start using Vue components (ie. mobile nav and the SRS bar chart)


## History

I started this site in 2006 with barebones php 4. As such the project has a lot of legacy code.

- A custom / lightweight MySQL interface modelled after Zend Db (could realistically be refactored to the real Zend Db which was the idea originally, as I modelled the API very close to it). Thus it is fairly secure AFAIK due to proper escaping everything by programmatically building queries etc. However it's not using symfony's built in ORM's and therefore makes it difficult to just add in ready made plugins for symfony

- 90% of the front end was written around 2008-2010 when I was quite proficient with OO Javascript, however since then Javascript has exploded.. and a lot of the YUI 2 code would be so much easier to do nowadays with Vue JS

- The site was refactored to symfony many years ago. Not everything could be refactored easily, so there are bits and pieces that are not the "symfony way".

- Some things are probably just plain silly because I'm not a backend developer at heart. In particular, I never used the php package manager. I also never used the new php 5 syntax. There's no reason why we can't. I just haven't had much time to look into it.

At this stage the symfony 1.x backend is "good enough" to drive the templates, and the best thing we can do imho is write modern ES6 / VueJS code on the front end side while keeping the backend in a maintainable state.

There's definitely room for improving the backend, using Composer, etc. It's just not my main area of focus but those contributions are very welcome.