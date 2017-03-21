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

Development build is the default environment accessed via `index.php` or `index_dev.php` (same).

* **Legacy build** has "hot reload" through custom tool "Juicer" (see `batch/build` script for more info)
* **New VueJS & ES6 build** is not configured with hot reload and needs to be built with webpack before testing:
  ```bash
  $ npm run dev
  ```


## Test build

The test environment is accessed via `index_test.php`.

The **test** build is similar to production. It bypasses Juicer and requests minified css/js assets. It's useful to see the performance via browser dev tools "Network" tab: size of minified assets, number of requests, etc.

Since **test** bypasses Juicer, there is no "hot loading" and we have to build legacy assets + Vue assets:
```bash
$ batch/build
$ npm run build
```
