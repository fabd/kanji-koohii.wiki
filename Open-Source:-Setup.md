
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

Create configuration files which are excluded from public repo:
```shell
cp apps/koohii/config/app.example.yml apps/koohii/config/app.yml
cp apps/koohii/config/settings.example.yml apps/koohii/config/settings.yml
cp apps/koohii/config/juicer.config.example.php apps/koohii/config/juicer.config.php
```

Edit the base url in `app.yml` to whatever ServerName you use in your virtual host, for example:
```yml
  # The full URL for the application
  website_url:       'http://koohii.local'
```

Download (legacy) dependencies (YUI2 will be phased out eventually, but for now we need it):

1. Download and unzip [YUI 2.9.0 from YUI 2 Archives](http://yui.github.io/yui2/) wherever you like. If you want to keep everything in one place, create a subfolder with two underscores (see `.gitignore`), eg `lib/vendor/__downloads/yui_2_9_0`

2. Edit the `YUI2` path in `juicer.config.php`. Edit the same *fully qualified* path in *two* places. **NOTICE** how the path points to the `/build` subfolder in the YUI 2 installation.

```php
    // in the 'YUI2' key (first line)
    'YUI2'     => '/path/where/you/installed/yui_2.9.0/build',
    
    // in the 'MAPPINGS' section (last line)
    '/path/where/you/installed/yui_2.9.0/build' => 'build/yui2'
```

Edit the remaining (7) path names in `juicer.config.php` to point where you cloned the repo, for example (replace `/home/user/github/kanji-koohii`in the line below):
```shell
sed 's+KANJI-KOOHII-PATH+/home/user/github/kanji-koohii+' apps/koohii/config/juicer.config.example.php
```

Install node modules (webpack2, babel and vuejs):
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
