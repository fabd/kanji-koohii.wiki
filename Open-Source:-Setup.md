
## First time setup

Create the `.htaccess` file:

```shell
cp doc/setup/.htaccess web/
```

Install node modules:

```shell
npm install
```

Generate favicons:

- See [batch/favicons/README.md](batch/favicons/README.md)


## Development build

```bash
$ npm run dev
```

## Production build

What production build looks like:

1. Build and minify legacy Javascript (YUI2)
```shell
batch/build
```

2. Build VueJS components, transpile with Babel, minify
```bash
$ npm run build
```
