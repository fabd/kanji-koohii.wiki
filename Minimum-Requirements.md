## Browser Features

**Summary**
- only MODERN browsers. **Android** 4.4. **IE**11. **iOS**7.1+
- less than 3% of the Kanji Koohii users are on IE, **96.57% of which are on IE11**

### CSS
**flex** [can be used](http://caniuse.com/#feat=flexbox) albeit known issues for Safari 10, IE11.

### Javascript
Browsers that support **EcmaScript 5** : it's what Babel transpiles to (from ES2015).

## Mobile

The baseline for testing is **360px** (as in "Iphone 6" in Chromium's device toolbar).

320px (iPhone 5) is tested and simple issues are fixed, but otherwise no significant time is invested as long as it's usable.

Considerations: it is challenging enough to make a single entry point for both mobile and desktop.


## Internet Explorer

Less than 3% of the Kanji Koohii users are on Internet Explorer, see Audience below, **96.57% of which are on IE11** !

IE10 minimum because of things like [transitions](http://caniuse.com/#feat=css-transitions), [Element.classList](http://caniuse.com/#feat=classlist), etc.

Based on audience stats, IE10 _does not need to be supported at all_. Oddly enough IE8 and IE9 users together are _six times_ as much as the IE10 users! And we can't support IE8, IE9. IE10 users account for 0.012% of the audience, across all other browsers.


## Statistics

Browser usage (Google Analytics): ~53% Chrome, ~20% Firefox, ~18% Safari, _less than 2.5%_ Internet Explorer, ~1% Edge, ... 
