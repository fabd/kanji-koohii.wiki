### General aliases

Suggestions for use in your OS X / Ubuntu terminal.

The general `sf` alias for symfony cli (which I use mostly for clearing caches): 
```shell
alias sf='php lib/vendor/symfony/data/bin/symfony'
```

You can alias binaries from node modules like so:
```shell
alias webpack=./node_modules/.bin/webpack
```

### Grep

I constantly use **grep** to find my way around code I wrote a while ago. I also constantly use it to figure out where a function, constant or CSS rule is used, to determine what can be phased out when refactoring. It helps to filter out all the build files as well as node_modules:

```shell
greptk() {
  grep $@ --color=auto -inr \
          --include=*.{css,html,ini,js,php,psc,sql,tpl,vue,yml} \
          --exclude=*{.min.js,.juiced.js,.min.css,.juiced.css} \
          --exclude-dir=node_modules . ;
}
```


### Sublime Text Project Configuration
Likewise for **Sublime Text** you may want to edit the project file to get better matches when navigating the repository:

```json

{
  "folders":
  [
    {
      "path": "Sites/public_html/koohii",
      
      "file_exclude_patterns": [
        "Sites/public_html/koohii/.git",
        "Sites/public_html/koohii/apps/backend",
        "Sites/public_html/koohii/cache",
        "Sites/public_html/koohii/node_modules",
        "Sites/public_html/koohii/web/build",
        "*.bak",
        "*.dat",
        "*.juiced.css",
        "*.juiced.js",
        "*.min.css",
        "*.min.js",
        "*.mwb",
        "*.utf8"
      ]
    }
  ],
  "settings":
  {
    "tab_size": 2,
    "translate_tabs_to_spaces": true
  }
}
```

### Searching & Replacing

I love VIM and Sublime Text but **for wide search and replace operations** I prefer to use [regexxer](http://regexxer.sourceforge.net/). It provides solid visual feedback when doing dangerous operations. Of course it's a good idea also to make a new commit for such operations so the changes can be tracked. Regexxer is available in the Ubuntu Software Center.

