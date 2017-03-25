## First time setup

### Pre-requisites

**NOTE** php 5 is required currently as the web host runs php5 (we can potentially upgrade but the code base has a few hiccups in php7).

Setup your **LAMP** environment (php/Apache/MySQL), nothing special with the virtual host:

```apache
<VirtualHost *:80>
  ServerName     koohii.local
  DocumentRoot   /home/fab/Sites/github/kanji-koohii/web
  
  <Directory "/home/fab/Sites/github/kanji-koohii/web">
    AllowOverride All
    Require all granted
  </Directory>
</VirtualHost>
```

### Config files

Init some directories:
```shell
mkdir cache log
chmod 777 cache log
mkdir -p web/build
chmod 777 web
chmod 777 web/build
```

Create config files:
```shell
cp doc/setup/dot_htaccess web/.htaccess
cp apps/koohii/config/app.example.yml apps/koohii/config/app.yml
cp apps/koohii/config/settings.example.yml apps/koohii/config/settings.yml
cp apps/koohii/config/juicer.config.example.php apps/koohii/config/juicer.config.php
```

Edit the base url in `app.yml` to whatever ServerName you use in your virtual host, for example:
```yml
  # The full URL for the application
  website_url:       'http://koohii.local'
```

### Dependencies

Download (legacy) dependencies (YUI2 will be phased out eventually, but for now we need it):

1. Download and unzip [YUI 2.9.0 from YUI 2 Archives](http://yui.github.io/yui2/) wherever you like. If you want to keep everything in one place, create a subfolder with two underscores (see `.gitignore`), eg `lib/vendor/__downloads/yui_2_9_0`

2. Edit the `YUI2` path in `juicer.config.php`. Edit the same *fully qualified* path in *two* places. **NOTICE** how the path points to the `/build` subfolder in the YUI 2 installation.

```php
    // in the 'YUI2' key (first line)
    'YUI2'     => '/path/where/you/installed/yui_2.9.0/build',
    
    // in the 'MAPPINGS' section (last line)
    '/path/where/you/installed/yui_2.9.0/build' => 'build/yui2'
```

**Edit the remaining path names** in `juicer.config.php`. Replace `/home/user/github/kanji-koohii` with the full path where you cloned the repo. Be careful to keep the trailing folders. For example:
```php
  'FRONT'    => '/home/user/github/kanji-koohii/lib/front',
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