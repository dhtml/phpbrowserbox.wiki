This page describes how PHPBrowserBox is able to support multiple versions of PHP via the Support Packages.

**Table of Contents**

- [What Are Support Packages!](#what-are-support-packages)
- [Support Package Structure!](#hsupport-package-structure)
- [Download Support Package](#download-support-package)
- [Install Support Package](#install-support-package)
- [Update Support Package](#update-support-package)


## What Are Support Packages!
The support packages are binary files that contain Apache, PHP, MySQL along with their default configuration and phpbrowserbox configuration template.
They are meant to provide a plug-and-play support for different versions of PHP along with their server and MySQL support.
Earlier versions of PHPBrowserBox usually come with one version of php support out of the box. But the new version 5.0 has introduced the use of support packages to allow flexible of selecting what support package to use.
The support packages are not compulsory if you just wish to run HTML. And if you for example, you are not going to be running MySQL, you can just delete it from the support pack and turn it off in the application.json settings.

## Support Package Structure!
You can take a look at the folder structure of the application to figure out how the support package fits into the application.

## Download Support Package!
You can download any of the available support packages:
* [php 7.0 support]()
* [php 7.3 support]()
* [php 7.4 support]()
* [php 8.0 support]()
* [php 8.1 support]()
* [php 8.2 support]()

## Install Support Package!
After downloading the required support file and extracting the binary folder to "phpbrowserbox/app/bin".
Please install VC_redist in the "phpbrowserbox/app/dist" directory compatible with your system. Without this installed on a PC, PHP may not work.

## Update Support Package!
Look at the version of PHP for the support package e.g. you can update php 7.4.0 with 7.4.9. It is just a matter of replacing the binaries, but ensure you do not delete the php.ini.phpbrowserbox inside.
This applies to Apache and MySQL as well.
* The Apache are downloaded from - https://www.apachelounge.com/download/.
* MySQL Binaries are downloaded from - https://dev.mysql.com/downloads/mysql/
* PHP Binaries are downloaded from - https://windows.php.net/downloads/releases/archives/
