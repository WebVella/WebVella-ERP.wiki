The plugin is installed currently by pasting the plugin distribution folder in the system's wwwroot -> plugins folder. There on system startup, it will be checked for a manifest.json file and loaded accordingly.

The typical contents of a plugin are:

```
/assets
/binaries
/css
/lib
/providers
/templates
manifest.json <-- mandatory
your-angular-controller.module.js
your-angular-controller-view.view.html
```

## Manifest.json file (mandatory)
This is a mandatory file, that is used by the system to properly initialize and load your plugin. Without it, the system will not consider your pack as a plugin.
All contents of this file should be in a JSON format. An example manifest.json is

```javascript
{
	"name": "webvella-projects",
	"url": "http://webvella.com",
	"description": "Project management plugin for WebVella ERP",
	"version": 20160613,
	"company": "WebVella",
	"company_url": "http://webvella.com",
	"plugin_page_url": "http://webvella.com",
	"author": "Iglika Raykova,Bozhidar Zashev,George Raykov,Rumen Yankov,Todor Uzunov",
	"repository": "",
	"license": "Apache License 2.0",
	"settings_url": "",
	"icon_url": "",
	"load_priority": 15,
	"libraries": {
		"css": [
		],
		"js": [
		]
	},
	"module": {
		"css": [
			"/plugins/webvella-projects/css/styles.css"
		],
		"js": [
			"/plugins/webvella-projects/base.module.js",
			"/plugins/webvella-projects/user-dashboard.module.js",
			"/plugins/webvella-projects/user-sprints.module.js",
			"/plugins/webvella-projects/providers/projects.service.js",
			"/plugins/webvella-projects/template-controllers.js",
			"/plugins/webvella-projects/providers/task-comments.controller.js",
			"/plugins/webvella-projects/providers/bug-comments.controller.js",
			"/plugins/webvella-projects/providers/project-timelog-report.controller.js"
		],
		"wvApp_injects": [ "webvellaProjects" ]
	}
}
```
The properties of this JSON objects are:
#### name
This is the unique name for your plugin. By design, it should always start with your company name or a string that differs you from others. If there are two plugins in the system with the same name, the system may produce unexpected results.
#### url
The plugins webpage.
#### description
A few words about the plugin.
#### version
What is the current plugin's version included in this distribution. Have in mind that this version may differ from the database version of the plugin defined on plugin initialization. The database version is defined in the plugin_data entity and is not presented to the user. The manifest file version is presented to the user.
#### company
The company behind the plugin.
#### company_url
The website of the company.
#### plugin_page_url
In most cases a local page for the system, where the end user can get some more info about the plugin or/and where the plugin manual is. In most cases distributed and maintained as the plugin distribution pack.
#### author
Comma separated list of the people developing the plugin
#### repository
URL where the latest plugin version pack can be found. Will be used for plugin updates in the future
#### license
The license under which the plugin is distributed. All WebVella ERP plugins are distributed under "Apache License 2.0"
#### settings_url
The url of the plugin settings page, where the user can configure the current plugin's installation. In most cases distributed and maintained as the plugin distribution pack.
#### icon_url
The thumbnail url which will be loaded as graphical representation of the plugin in some pages.
#### load_priority
Can define the order in which the plugin's "PluginStartup" will be executed, if there is some need for that. The default we use is 15. In this way one plugin startup methods can be executed before another plugin ones.
#### libraries
Object that has two properties - js and css. It represents urls to external CSS or JS libraries your plugin can be using. They will be inserted in the Page render as follows:

* **css** - in the page meta before your own plugin's css files.
* **js** - in the page body, before angular application definition and before your own plugin's js files.

#### module
Object that has three properties - js, css and wvApp_injects. They will be inserted in the Page render as follows:

* **css** - in the page meta after the plugin's external libraries css files.
* **js** - in the page body, after angular application definition and external libraries js files.
* **wvApp_injects** - list of angular modules that need to be injected during the application definition, after the core system ones are defined.

## Assets folder
This folder is used for distributing images and video files, you may need in your plugin. Example: avatar.png
## Binaries folder
This is special folder that can include your plugin's csharp library file. It will be loaded during the system initialization. All methods within this library that have attribute

```csharp
[PluginStartup]
```
will be executed during startup. Example: WebVella.ERP.Project.dll.
Have in mind that during plugin development, if properly set up, instead of this file, the referenced library will be loaded.
## Css folder
The place for any css files your plugin may have.
## Lib folder
The place for any external JS libraries your plugin may need.
## Providers folder
Your own angular services and directives you may need.
## Templates folder
The place for html templates that are not related to controllers and you may need (for switching the default template for a record view in example).
