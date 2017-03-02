## Summary

- I haven't yet used syntax transformers like SASS. In general I find I don't really need them. Keep in mind part of this is because the custom tool I wrote, *Juicer*, supports variables formatted `%LIKE_THIS%`. These variables can be definied in the Juicer config file (`apps/koohii/config/Juicer.config.php`).

- I'm not against using these tools, just haven't found a need for it yet. I prefer not to use and add dependencies however unless I see a real productivity gain for it.

- The main cascade is "general styles" & general content formatting, followed by component / area specific styles.

- In general I prefer to over-specify properties in order to keep things organized as components. In other words I use a mix of the "atomic css" and "semantic css" approach. A little bit of "atomic" styles  can be found at the beginning of `main.juicy.css`.


## Boostrap

- **Bootstrap** v3 was introduced as the baseline, although very little of it is used. Ideally build a minimal version of Bootstrap with the reset, grid, buttons, and not much else. Practically everything else is easy to do like panels, and tend to have to be remade for Vue components anyway (and the Bootstrap-Vue frameworks I've seen are not very convincing either). The main use of Bootstrap was to have some kind of reset where the default text, headings, buttons was larger so it gave a better baseline for the mobile / responsive update.

## Conventions

Keep in mind that the site code has been modified over many years and many of these conventions were not there at the beginning. Code can be refactored but the idea is to try to use more conventions when writing new code, and leave the legacy code as it is to avoid breaking things.

* CSS classes used by Javascript code use a `Js` prefix (eg. `JsToggle`)
* Modifiers use a `is-` prefix, eg. `.panel.is-centered`
* Use `k-` prefix to namespace (optional), usually when you can't come up with a unique enough class like `panel` make it a `k-panel` so it won't collide now or in the future with frameworks like Bootstrap, AND it makes it easier to refactor with more unique strings that can be more easily matched with search/replace or grep.
* I don't like the double underscore BEM syntax, and imho it is subjective as to what is a "block" and what is an "element" in most examples I've seen. The idea of using more unique class names and simplifying the selectors is good though so I use something similar to reduce issues with overpowering IDs.
