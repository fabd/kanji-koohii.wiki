A **dev** and **build** scripts are declared in `package.json`.

## Symfony

Create a symfony cli alias if not done yet:
```shell
alias sf='php lib/vendor/symfony/data/bin/symfony'
```

When you rename or add a new php class, clear the config:
```bash
$ sf cache:clear --type=config
```

You can also do a full cache clear, which includes all cached templates (cached component and partial views):
```bash
$ sf cache:clear
```

## Development build

Development build is the default environment, it is accessed via `index.php` or `index_dev.php`

In development only the Vue bundle needs to be built. "Hot reload" for Vue files is not implemented in the webpack config. Custom tool **Juicer** takes care of "hot loading" packaged css/js in development via a mod_rewrite rule (see `batch/build` for more info).

In short: legacy code has "hot reload", new VueJS & ES6 code using webpack is not configured with hot reload and needs to be built before testing:
```bash
$ npm run dev
```

## Test build

The test build is access via `index_test.php`

The **test** environment is useful for testing changes before going in production. It will bypass minified assets and reference build files, which could highlight some problems.

It is also useful to keep an eye on performance as the Network tab in the browser dev tools will show the minified assets size, number of requests and such.

If you want to know more about how environment affects css/js assets see documentation in `/batch/build`.

Since **test** uses the minified files, and bypasses Juicer, we have to build before we can see results in the browser:

```bash
$ batch/build
$ npm run build
```

Note there are two steps: essentially "legacy" build, and the new webpack based build for VueJS frontend.
