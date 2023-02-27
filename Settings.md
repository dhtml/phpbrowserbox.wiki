This page describes options that can be found in the "phpbrowserbox/app/application.json" file.

## application

Current Structure
```
{
	"main": "/startup/index.html",
	"baseUrl": "/info.php",
	"devtools": false,
	"apache_port": 81,
	"mysql_port": 3308,
	"loading_delay": 3000,
  "nodeIntegration": false,
	"autoHideMenuBar": true,
	"config": {
		"startup": true,
		"apache": false,
		"mysql": false
	}
}
```

5. mysql_port: This is the default mysql_port. You can change this to avoid clashing with any other mysql running. Normal port for mysql is 3306.
6. loading_delay: This is the time delay between loading the baseUrl after the startup html is loaded.
7. autoHideMenuBar: This determines if the menu of the application loads or not. Note that CTRL+R will cause page refresh.


### main
Default value: "/startup/index.html"
Set this to the location of the HTML file you want the application to load at startup.

### baseUrl
Default value: "/"
Set this to the base url you wish to load the php application. / is the fault url of htdocs.
This is equivalent to http://localhost:81/
Changing the value to "/phpmyadmin" means when evaluated by the app, the baseUrl will be "http://localhost:81/phpbrowserbox"

### apache_port
Default value: "81"
The port to load the apache server. This ensures that there is no conflict with an existing server.
Running on port 81 means you can access the app via http://localhost:81 on a regular browser while phpbrowserbox is running.


### mysql_port
Default value: "3308"
The port to load the mysql server. You can change this to avoid clashing with any other mysql running. Normal port for mysql is 3306.

### devtools
Default value: false
If set to true, chrome devtools will load inside the browser. You can trigger devtools by pressing "F12" function key when PHPBrowserBox is fully loaded.

### nodeIntegration
Default value: false
If set to true, this will enable your application to support NODE Modules in the frontend JS.

### loading_delay
Default value: 3000

This is the time delay in milliseconds between loading the baseUrl after the startup html is loaded.

### autoHideMenuBar
Default value: true
This determines if the menu of the application loads or not. Note that CTRL+R will cause page refresh.
Setting the value to true means that the menubar is hidden.

### config::startup
Default value: true
When set to true, the application will load the main page once launched.
This can be used as a splash screen.

### config::apache
Default value: false
When set to true, the application will load apache server provided by the [support package](Knowledge-Base#php-support-packs). And the application will also launch the baseUrl after apache has finished loading successfully.


### config::mysql
Default value: false
When set to true, the application will load mysql server provided by the [support package](Knowledge-Base#php-support-packs)


### icon
If you would like to change the icon that is embedded in the
executable file then do the following steps:

  1. Download [Resource Hacker](http://www.angusj.com/resourcehacker/) and run it.
  2. From the "File" menu select open, navigate and choose "phpbrowserbox.exe".
  3. On the left side there should be a tree control, expand "/Icon Group/128/1033", right click on the "1033", select "Replace Resource..." and replace that resource with your icon.
  4. That's it, save it and see the changes by running the executable file.

When you change icon embedded in the executable file you do not
need to set it anymore in the settings file.

### default_size
Default value: [1024, 768]

Default size of the window, width & height.
