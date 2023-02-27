Using your web browser to troubleshoot and debug PHPBrowserBox.

### Background

In the course of development, you may wish to make use of different tools which may not necessarily be shown inside PHPBrowserBox.

For example, you may wish to setup phpMyAdmin and other tools into the "phpbrowserbox/app/htdocs" directory.
To access these tools into the browser, you need to keep in mind that while phpbrowserbox is running, a fully-loaded LAMP server is running in the background, and you can access the content via http://localhost:81
Where it is assumed that apache port is 81 based on the application.json configuration directive
