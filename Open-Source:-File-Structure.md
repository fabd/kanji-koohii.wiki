
### Project Configuration

    /config/ProjectConfiguration.class.php

### Application Configuration

    apps/koohii/config/
    ... app.yml                       
    ... autoload.yml
    ... cache.yml                     
    ... factories.yml                 
    ... filters.yml                   
    ... koohiiConfiguration.class.php 
    ... routing.yml                   
    ... security.yml                  
    ... settings.yml
    ... view.yml

The app configuration overrides Symfony's defaults:

    lib/vendor/symfony/lib/config/config/
    ... autoload.yml
    ... factories.yml
    ... settings.yml

### Juicer

Juicer is a custom build tool which packages css/js with provided assets (typically images) into the `web/build/' folder for production environment.

    apps/koohii/config/juicer.config.php

