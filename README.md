vsani@DESKTOP-7NIGLCS MINGW64 ~/OneDrive/Рабочий стол/Нетололгия практика/Веб разработчик/composer (main)
$ cat composer.json
{
    "name": "vsani/composer",
    "description": "Homework composer_1",
    "type": "library",
    "license": "proprietary",
    "authors": [
        {
            "name": "Aleksandr"
        }
    ],
    "minimum-stability": "stable",
    "require": {}
  }

vsani@DESKTOP-7NIGLCS MINGW64 ~/OneDrive/Рабочий стол/Нетололгия практика/Веб разработчик/composer (main)
$ composer require --dev psr/log
Composer could not detect the root package (vsani/composer) version, defaulting to '1.0.0'. See https://getcomposer.org/root-version
./composer.json has been updated
Composer could not detect the root package (vsani/composer) version, defaulting to '1.0.0'. See https://getcomposer.org/root-version
Running composer update psr/log
Loading composer repositories with package information
Updating dependencies
Lock file operations: 1 install, 0 updates, 0 removals
  - Locking psr/log (3.0.2)
Writing lock file
Installing dependencies from lock file (including require-dev)
Package operations: 1 install, 0 updates, 0 removals
  - Downloading psr/log (3.0.2)
  - Installing psr/log (3.0.2): Extracting archive
Generating autoload files
No security vulnerability advisories found.
Using version ^3.0 for psr/log

vsani@DESKTOP-7NIGLCS MINGW64 ~/OneDrive/Рабочий стол/Нетололгия практика/Веб разработчик/composer (main)
$ cat composer.json | grep -A 2 '"require-dev"'
    "require-dev": {
        "psr/log": "^3.0"
    }
