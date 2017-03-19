## First time setup

### Pre-requisites

Setup your **LAMP** environment (php/Apache/MySQL) and create a virtual host (nothing special here):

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

### Config files

Create config files:
```shell
cp doc/setup/.htaccess web/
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

Edit the remaining path names in `juicer.config.php`. Replace `/home/user/github/kanji-koohii` with the full path where you cloned the repo. Be careful to keep the trailing folders. For example:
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

### Generate favicons

- See [batch/favicons/README.md](batch/favicons/README.md)


### Build Tools

*You can do this later. These tools are used when building for "test" & "production" environments.*

NOTE: these tools should be merged into npm but for now I don't want to risk messing up everything. I don't know if the tools behave differently in the npm version. For a quick install I created an archive with **yuicompressor** and **closure** jar files.

Download [koohii_tools.zip](http://....) and unzip from the root folder:
```shell
$ unzip koohii_tools.zip
```

Creates files:

    batch/tools/closure/closure-compiler.jar  (v20160911)
    batch/tools/yuicompressor/yuicompressor-2.4.8.jar

As you can see they are jar files which will work on Linux or OS X with the Java runtime installed.
