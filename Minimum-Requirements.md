# Minimum Requirements

Browsers that support **EcmaScript 5** : it's what Babel transpiles to (from ES2015).

IE10 minimum because of things like [transitions](http://caniuse.com/#feat=css-transitions), [Element.classList](http://caniuse.com/#feat=classlist), etc.

# Browser Features

**flex** [can be used](http://caniuse.com/#feat=flexbox) albeit known issues for Safari 10, IE11.

## Mobile

The baseline for testing is 360px (as in "Iphone 6" in Chromium's device toolbar).

320px (iPhone 5) is tested and simple issues are fixed, but otherwise no significant time is invested as long as it's usable.


## Internet Exploder

Less than 3% of the Kanji Koohii users are on Internet Explorer, see Audience below, **96.57%** of which are on IE11 !

In theory, IE10 is supported. But based on audience stats, it can be dropped if any significant time needs to be invested for compatibility. particularly so because ...

... both IE8 and IE9 have _three times_ as much use compared to IE10 (~0.50% vs ~1.50%). Remember, those percents are from the 3% of all IE versions.


## Audience

Kanji Koohii audience according to Google Analytics: ~53% Chrome, ~20% Firefox, ~18% Safari, _less than 2.5%_ Internet Explorer, ~1% Edge, ... 
