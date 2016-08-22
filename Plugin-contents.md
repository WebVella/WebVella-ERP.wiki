The typical contents of a plugin are:

```
/assets
/binaries
/css
/lib
/providers
/templates
manifest.json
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
Where the end user can get some more info about the plugin or/and where the plugin manual is.
#### author
Comma separated list of the people developing the plugin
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
