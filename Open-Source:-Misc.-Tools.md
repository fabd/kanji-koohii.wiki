### General aliases

The general `sf` alias for symfony cli: 
```shell
alias sf='php lib/vendor/symfony/data/bin/symfony'
```

You can alias binaries from node modules like so:
```shell
alias webpack=./node_modules/.bin/webpack
```

### Grep

Here is a suggested grep alias to filter out all the build files as well as node_modules:

```shell
greptk() {
  grep $@ --color=auto -inr \
          --include=*.{css,html,ini,js,md,php,psc,sql,tpl,vue,yml} \
          --exclude=*{.min.js,.juiced.js,.min.css,.juiced.css} \
          --exclude-dir=node_modules . ;
}
```


### Sublime Text Project Configuration
For **Sublime Text** you may want to edit the project file to get better matches when navigating the repository:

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
