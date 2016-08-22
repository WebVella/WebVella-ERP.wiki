The typical contents of a plugin are:

```
/assets
/binaries
/css
/lib
/providers
/templates
manifest.json
some-other-files.other
```

## Assets folder
This folder is used for distributing images and video files, you may need in your plugin. Example: avatar.png
## Binaries folder
This is special folder that can include your plugin's csharp library file. It will be loaded during the system initialization. All methods within this library that have attribute

'''csharp
[PluginStartup]
'''
will be executed during startup.