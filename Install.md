Install use composer.

Download composer
```
$ curl -s https://getcomposer.org/installer | php
```

Add call-curl repository to you composer.json
```json
{
    "require": {
        "bulton-fr/call-curl": "@stable"
    }
}
```

Execute the command
```
$ php composer.phar install
```