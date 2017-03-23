## Gitter

Don't hesitate to [ask questions on Gitter](https://gitter.im/kanji-koohii/development) (development room). I know the codebase very well (obviously) and this will help me prioritize what to document.

## Symfony Framework

Note: ask me on Gitter this will save you a lot of time.

Here are the two most useful PDF docs for symfony 1.X framework.

I recommend to download them, so you can search them and bookmark useful pages.

* [The Definitive Guide to symfony](http://www.symfony-project.org/get/pdf/book-1.2-en.pdf) (PDF)<br>
  *Good for an overview of the Controller, View and Model layers.*
* [The Symfony Reference Book](http://www.symfony-project.org/get/pdf/reference-1.4-en.pdf) (PDF) [Online](http://symfony.com/legacy/doc/reference)<br>
  *In depth reference for the yml config files.*


## Koohii Documentation

Plan is to create a quick reference with *docute* or similar. I do have a reference which is cumbersome to edit, so I'll convert it gradually to an online docs. Again, don't hesitate to ask anything [on Gitter](https://gitter.im/kanji-koohii/development) that will help me figure out what to document first.


## Database Structure & SQL Queries

The admin account has a log of SQL queries at the bottom of the page (or you'll want to change [this check](https://github.com/fabd/kanji-koohii/blob/master/lib/core/coreDatabase.php#L67) in coreDatabase.php). A log of SQL queries will be shown at bottom of page.

Copy/paste those queries on MySQL Workbench or the mysql CLI and experiment with it.

You can also use `EXPLAIN <query>` to see how indexes are used, also check that new queries don't use "temporary" (which can potentially be on disk).
