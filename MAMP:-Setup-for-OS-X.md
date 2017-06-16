## Setting up Kanji Koohii with MAMP on OS X

Install [MAMP](https://www.mamp.info/en/). Start it and chose **php7** in the preferences.

We will set up a virtual host so we access the development website as `http://koohii.local`

* You could just use "localhost", but this allows to run more than one app.
* The virtual host also let us store the github repo somewhere convenient.


### Add host name to /etc/hosts

`$ sudo nano /etc/hosts`

```
127.0.0.1       localhost

127.0.0.1       koohii.local
```

### Enable virtual hosts

Uncomment this line somewhere around line 585 in **/Applications/MAMP/conf/apache/httpd.conf**

```
# Virtual hosts
Include /Applications/MAMP/conf/apache/extra/httpd-vhosts.conf
```

### Edit virtual hosts

Edit **/Applications/MAMP/conf/apache/extra/httpd-vhosts.conf**. In this example I store the repo under ~/Sites/kanji-koohii :

```apache
NameVirtualHost *:80

<VirtualHost *:80>
  DocumentRoot   /Applications/MAMP/htdocs
  ServerName     localhost
</VirtualHost>

<VirtualHost *:80>
  ServerName     koohii.local
  DocumentRoot   /Users/fab/Sites/kanji-koohii/web
</VirtualHost>
```

If you are having trouble, start Apache on the Terminal. It doesn't quite work that way, but you can see error messages if the config files are invalid. Once error is fixed, start/stop Apache via MAMP.

```bash
cd /Applications/MAMP/bin
./startApache.sh
```

### Snippets for Terminal

Add this to .bash_login or .bash_profile for mysql on the command line

```bash
export MAMP_BIN_PATH=/Applications/MAMP/Library/bin
export MAMP_DB_PATH=/Applications/MAMP/db/mysql56

export MAMP_SQL_USR=root
export MAMP_SQL_PWD=root

alias mysql=$MAMP_BIN_PATH/mysql
alias mysqldump=$MAMP_BIN_PATH/mysqldump

# MySQL disk usage
alias dusql='sudo du -ch -d1 $MAMP_DB_PATH'
```

Here is an example alias to use mysql and Koohii database in development. Note `koohii_db`, the database name.

```bash
alias dbkanji='mysql -h localhost -u $MAMP_SQL_USR -p$MAMP_SQL_PWD -D koohii_db --default-character-set=utf8 --local-infile=1'
```

### MySQL Workbench

Of course it's much easier to experiment queries and inspect the database in [MySQLWorkbench](https://dev.mysql.com/downloads/workbench/), once MAMP is started just use port 3306 and root:root login.


### Next

Continue with [first time setup](https://github.com/fabd/kanji-koohii/wiki/Open-Source:-First-Time-Setup) of the repository.