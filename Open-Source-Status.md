The website code is not currently published on Github in full for various reasons.

Because it has been maintained _for the past ten years_, it's not in a state which I believe is conducive to good collaboration due to having lots of legacy code and dependencies.

## Todos

- [ ] Contributing guide (Development Setup, Project Structure, Pull Request Guidelines)
- [ ] [Refactoring Roadmap](https://github.com/fabd/kanji-koohii/issues/54)
- [ ] LICENSE (likely, CC-BY-NC-SA)
- [ ] Organize repo
  - [ ] Move sensitive information such as passwords salt to a .gitignore'd file (or even move it outside of the root dir. to be extra safe)


## Open Source Milestone

I still intend to open the code eventually, when I am confortable handling contributions.

To that effect, there is a [Open Source Milestone](https://github.com/fabd/kanji-koohii/milestone/3) which will collect important items towards that goal. Typically, refactoring that doubtless nobody is interested to do and MUST happen otherwise accepting contributions make the project unmaintainable.

Things that come to mind:

* a lot of php templates need to move to the front end via VueJS components
* cleaning up a lot of old CSS that is obsolete
* creating a custom build of Bootstrap (otherwise people think they can use any classes in there, and then it becomes impossible to make the production build leaner)
* ... probably moving to Bootstrap 4

I also catch up a TON in late 2016, so I have only just started:

* implementing a webpack 2 build with Babel transpiling
* using ES2015 (still not possible in old code, which uses YUI 2)
* start integrating some tools from npm modules
* using VueJS 2 (starting with the mobile Side Nav component which is a custom VueJS instanced component)

So I also have to ditch a lot of old YUI2 / oldschool Javascript to drop dependencies, so I can finally drop YUI 2 altogether. 


## History

Here I will describe some of the challenges I have with the code base (briefly):

- started in 2006 learning php and web development with barebones footer / header includes...
- refactored to a lightweight / minimal version of symfony 1 while learning MVC
- several years later finally transitioned to the real symfony 1.x framework (at that point using symfony 2 would be a full rewrite)

However still lots of legacy code such as:

- a custom / lightweight MySQL interface modelled after Zend Db (could realistically be refactored to the real Zend Db which was the idea originally, as I modelled the API very close to it). Thus it is fairly secure AFAIK due to proper escaping everything by programmatically building queries etc. However it's not using symfony's built in ORM's and therefore makes it difficult to just add in ready made plugins for symfony
- 90% of the front end was written around 2008-2010 when I was quite proficient with OO Javascript, however since then Javascript has exploded.. and a lot of the YUI 2 code would be so much easier to do nowadays with Vue JS
