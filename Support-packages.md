This page describes how PHPBrowserBox is able to support multiple versions of PHP, MySQL and Apache via the Support Packages.

**Table of Contents**

- [Download Support Package](#download-support-package)
- [What Are Support Packages!](#what-are-support-packages)
- [Support Package Structure!](#support-package-structure)
- [Install Support Package](#install-support-package)
- [Update Support Package](#update-support-package)

## Download Support Package!

You can download any of the available support packages:

- [php 7.0 support](https://github.com/dhtml/phpbrowserbox/releases/tag/phpbrowserboxv5support)
- [php 7.3 support](https://github.com/dhtml/phpbrowserbox/releases/tag/phpv7.3supportpackage)
- [php 7.4 support](https://github.com/dhtml/phpbrowserbox/releases/tag/phpv7.4supportpackage)
- [php 8.0 support](https://github.com/dhtml/phpbrowserbox/releases/tag/phpv8.0supportpackage)
- [php 8.1 support](https://github.com/dhtml/phpbrowserbox/releases/tag/phpv8.1supportpackage)
- [php 8.2 support](https://github.com/dhtml/phpbrowserbox/releases/tag/phpv8.2supportpackage)

## What Are Support Packages!

The support packages are binary files that contain Apache, PHP, MySQL along with their default configuration and phpbrowserbox configuration template.
They are meant to provide a plug-and-play support for different versions of PHP along with their server and MySQL support.
Earlier versions of PHPBrowserBox usually come with one version of php support out of the box. But the new version 5.0 has introduced the use of support packages to allow flexible of selecting what support package to use.
The support packages are not compulsory if you just wish to run HTML. And if you for example, you are not going to be running MySQL, you can just delete it from the support pack and turn it off in the application.json settings.

## Support Package Structure!

You can take a look at the folder structure of the application to figure out how the support package fits into the application.

Take note: inside each of the binary, there are specific configuration files for each of the softwares:

1. Apache : app/bin/apache/conf/httpd.conf.phpbrowserbox (will replace httpd.conf at run-time)
2. PHP : app/bin/php/php.ini.phpbrowserbox (will replace php.ini at run-time)
3. MySQL : app/bin/mysql/my.ini.phpbrowserbox (will replace my.ini at run-time)

These configuration files are slightly different in each support packs, and they are the ones used by PHPBrowserBox at run-time. To configure those softwares, do your configuration inside those files above and any other place.

There are 2 main variables used in these configuration files:

1. %mysql_port% : which specify the port setup to run MySQL inside the application.json config file. This means you can use a different port from the default 3306 for MySQL.
2. %phpbrowserbox% : this is the root path of the phpbrowserbox at run-time.

## Install Support Package!

After downloading the required support file and extracting the binary folder to "phpbrowserbox/app/bin".
Please install VC_redist in the "phpbrowserbox/app/dist" directory compatible with your system. Without this installed on a PC, PHP may not work.

You can read more about the [Visual Studio Redistributable](VC_redist) here.

## Update Support Package!

Look at the version of PHP for the support package e.g. you can update php 7.4.0 with 7.4.9. It is just a matter of replacing the binaries, but ensure you do not delete the php.ini.phpbrowserbox inside.
This applies to Apache and MySQL as well.

- The Apache are downloaded from - https://www.apachelounge.com/download/.
- MySQL Binaries are downloaded from - https://dev.mysql.com/downloads/mysql/
- PHP Binaries are downloaded from - https://windows.php.net/downloads/releases/archives/
