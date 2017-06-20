## First time setup

### Pre-requisites

Kanji Koohii requires php**7.0+** / Apache / MySQL.

[Quick setup using MAMP on OS X](https://github.com/fabd/kanji-koohii/wiki/MAMP:-Setup-for-OS-X) with useful bash aliases.

*You can use Docker if you are experienced with that. I [gave up](https://github.com/fabd/kanji-koohii/issues/107#issuecomment-307790463) creating a docker image. MAMP does more or less the same anyway by isolating Apache, Php and MYSQL from your host OS.*


### Config files

Init some directories:
```shell
mkdir cache log
chmod 777 cache log
mkdir -p web/build
chmod 777 web
chmod 777 web/build
```

Create config files (private files):
```shell
cp doc/setup/dot_htaccess web/.htaccess
cp apps/koohii/config/app.example.yml apps/koohii/config/app.yml
cp apps/koohii/config/settings.example.yml apps/koohii/config/settings.yml
cp apps/koohii/config/juicer.config.example.php apps/koohii/config/juicer.config.php
```

Edit the base url in `apps/koohii/config/app.yml` to whatever ServerName you use in your virtual host, for example:
```yml
  # The full URL for the application
  website_url:       'http://koohii.local'
```

### Node modules

Install node modules (webpack2, babel and vuejs):
```shell
npm install
```

You may want to install **jshint** globally. Version 2.9.3 as of writing:
```shell
sudo npm install jshint -g
```

Do a first build of Vue components + extracted css
```shell
npm run dev
```

Should produce files `vue-bundle.raw.js` and `app-vue.css` in `web/build/pack/`.

### Generate favicons

Follow instructions in [batch/favicon/README.md](https://github.com/fabd/kanji-koohii/tree/master/batch/favicon) (you can do this later).

### Setup the database

Follow instructions in [kanji-koohii-files](https://github.com/fabd/kanji-koohii-files).

Then you should be able to run the site at:

    <hostname>/index_dev.php

### Build Tools

**NOTE**: *You can skip this part until you want to create a "test" build which uses minified assets.*

Download these tools which are referenced in `batch/build`:

* **YUI Compressor** : download [yuicompressor-2.4.8.jar](https://github.com/yui/yuicompressor/releases) and save it to: `batch/tools/yuicompressor/yuicompressor-2.4.8.jar`

* **Closure Compiler** : download [compiler-latest.zip](https://dl.google.com/closure-compiler/compiler-latest.zip) and move the jar file to `batch/tools/closure/closure-compiler.jar`


## Troubleshooting

Depending how your LAMP is setup, also look into this file if you bump into silent errors:
```
less /var/log/apache2/error.log
```

Another place to look into when `.juicy.css|js` files don't load properly, is to **view source** in browser and  click the css/js files, and look at the end. When Juicer fails the error message would be displayed there, eg.

    Error HTTP 500: ***EXCEPTION*** Could not create folder /home/.../web/build/yui2

This shouldn't happen if `web/build/` are both 777. If not 777, then create the folders so Juicer doesn't have to create them.