A **dev** and **build** scripts are declared in `package.json`.

## Node build

For whatever reason `npm run dev` broke, so the following aliases are used:

```bash
alias npmrundev='export NODE_ENV=development && webpack --hide-modules'
alias npmrunbuild='export NODE_ENV=production && webpack --hide-modules'
```

## Development build

Development build is the default environment accessed via `index.php` or `index_dev.php` (same).

* **Legacy build** has "hot reload" through custom tool "Juicer" (see `batch/build` script for more info)
* **New VueJS & ES6 build** is not configured with hot reload and needs to be built with webpack before testing:
  ```bash
  $ npmrundev
  ```


## Test build

The test environment is accessed via `index_test.php`.

The **test** build is similar to production. It bypasses Juicer and requests minified css/js assets. It's useful to see the performance via browser dev tools "Network" tab: size of minified assets, number of requests, etc.

Since **test** bypasses Juicer, there is no "hot loading" and we have to build legacy assets + Vue assets:
```bash
$ batch/build
$ npmrunbuild
```
