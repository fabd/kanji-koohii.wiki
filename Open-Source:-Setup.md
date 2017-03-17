
## First time setup

Setup your LAMP environement and create a virtual host (here is mine, nothing special):

```apache
<VirtualHost *:80>
  ServerName     koohii.local
  DocumentRoot   /home/fab/Sites/public_html/koohii/web
  
  <Directory "/home/fab/Sites/public_html/koohii/web">
    AllowOverride All
    Require all granted
  </Directory>
</VirtualHost>
```

Create the `.htaccess` file:
```shell
cp doc/setup/.htaccess web/
```

Create the main configuration file:
```shell
cp apps/koohii/config/app.example.yml apps/koohii/config/app.yml
```

Edit the base url in `app.yml` to whatever ServerName you use in Apache virtual host, for example:
```yml
  # The full URL for the application
  website_url:       'http://koohii.local'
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
