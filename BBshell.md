- [Preface](#preface)
- [How to determine PHP Version](#how-to-determine-php-version)
- [Using Composer In PHPBrowserBox](#using-composer-in-phpbrowserbox)
- [Download PHPBrowserbox](#download-phpbrowserbox)

## Preface

BBShell is a command-line utility that comes with the latest PHPBrowserBox. It is a customized command-prompt with a unique environment that comes with a suite of commands to allow you use and troubleshoot phpbrowserbox even better.

```
# composer install
```

## How to determine PHP Version

Sometimes, a composer may have this:

```
    "require": {
        "php": "^7.3|^8.0"
    }
```

But in reality, it may not actually run on PHP 7.3 and may only work on PHP 8.0.

So as far as PHPBrowserBox is concerned, the PHP version of a composer-based app is the PHP version in which the application works properly.

## Using Composer In PHPBrowserBox

As PHPBrowserBox is not shipped with composer, you are expected to have done a composer install on your own and bring your packaga-lock.json, your vendors folder as well into "htdocs" folder of phpbrowserbox.

## Download PHPBrowserBox

Now that you must have known the version of PHP that is required by your application. You now need to download PHPBrowserBox that will be compatible with your application.

You can head over to the [PHPBrowserBox Download Guide](Download-Phpbrowserbox) to download the correct version.
