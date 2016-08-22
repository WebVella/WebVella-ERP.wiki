The main goal of the csharp library development is to create a csharp managed assembly, which you will later include in the plugin binaries folder and distribute. 

With your own csharp code you can:

1. Create your own API controller which you can later use to call from angular and serve your own data.
2. Register webhooks and perform specific business tasks and plug them into system processes.
3. Listen for system notifications and perform tasks on certain predefined system events.

## Setup Visual Studio
When you want to develop a binary library for your plugin you need to perform the following steps:

1.**Add new project** to the WebVella.ERP solution - right click on the solution root in the Solution Explorer and choose to Add New Project -> .Net Core -> Class Library (.Net Core). Select appropriate name for the library. We suggest to start with your company name or unique string. (e.g. WebVella.ERP.Project)
2.**Add WebVella.ERP dependency** to your new library project.json. Your json should look like:
```javascript
{
  "buildOptions": {
    "emitEntryPoint": false
  },


  "frameworks": {
    "net46": {
      "frameworkAssemblies": {
        "System.Data": "4.0.0.0",
        "System.Xml": "4.0.0.0"
      }
    }
  },

  "dependencies": {
    "Microsoft.AspNetCore.Mvc.Abstractions": "1.0.0",
    "Microsoft.AspNetCore.Mvc.ViewFeatures": "1.0.0",
    "Microsoft.Extensions.Configuration.EnvironmentVariables": "1.0.0",
    "Microsoft.Extensions.Configuration.Json": "1.0.0",
    "WebVella.ERP": "1.0.0-*"
  }

}
```
3.**Add your new library as reference dependency** to the WebVella.ERP.Web by managing the latter project.json file.

4.**Create the plugin folder** in WebVella.ERP.Web -> wwwroot -> plugins according to the [package contents requirements](/WebVella/WebVella-ERP/wiki/Plugin-contents)

5.Get the **initial library published file** - to be loaded the plugin library needs to have some binary version in the plugin distribution folder. It does not need to be the current for now. It just needs to be there in order to load the plugin. To do that, make WebVella.ERP.Web as a Startup Project and publish it. Later find your library dll in the published content and copy it to the plugin distribution binaries folder in WebVella.ERP.Web -> wwwroot -> plugins (the one you created in step 3)

6.Test the setup by debuging a simple test method in your new library and see if the debuger will be interrupted by a breakpoint there. If so, your setup is correct and you can start development.

## Distribute your plugin csharp library
To do that you just need to copy the newest published version in the plugin binaries folder.

## Define and maintain database structure needed for the plugin
The way this is done is by defining a plugin startup method in your code. This is done by placing the attribute "[PluginStartup]" before a class definition in your plugin library. Example:

```csharp
[PluginStartup]
public class Startup
{
	public void Start(PluginStartArguments pluginStartArgs)
	{
	}
}
```

There should be a Start method in this class. Any code in this method will be executed on plugin startup. Have in mind that we have an entity "plugin_data" that is intended to store any vital plugin configuration and initialization data.
This entity has the following fields that are important for us - name, data. The "name" field should store our plugin name. The "data" field should store stringified json object needed for our plugin. There we define "version" as its property.

As more extensive example you can review the WebVella.ERP.Project library that is distributed with the base code. There you will find example how to store and read the current plugin database version, execute updates on the database or check for other plugins that the current plugin depends on.