When HeavySpleef is loading your add-on it requires some basic information about your add-on. These attributes are declared in the addon.yml which is located in the base source folder of your project. The table below covers all attributes which are available for use in an addon.yml.

Attribute | Required? | Description | Notes
--- | --- | --- | --- | ---
name | Yes | Defines the name of your add-on | This name also shows up in server logs and by using /spleef add-on list
version | Yes | The current version of your add-on | This string is being increased when you are updating your add-on
author | No | Uniquely defines the author of this add-on |
main | Yes | Defines the path to your class that extends the BasicAddOn | This string's format is a fully qualified Java class
i18n | No | If your add-on provides language support you have to options to load language files:<br>* resource: This loads existing language files from your jar. The user will not be able to edit language strings<br>* dynamic: This copies language files from your jar into the data folder of the add-on and loads them from there. The user will be able to edit language strings.
contributors | No | Defines additional contributors which were involved in the creation of the add-on 
commandClasses | No | Defines a list of fully qualified classes where commands should be registered |  Classes for commands can also be registered programmatically by calling `getCommandManager().registerSpleefCommand(<Class>, this);`
flags | No | Defines a list of flag classes | Flag classes can also be registered programmatically by calling `getFlagRegistry().registerFlag(<Class>, this);`
extensions | No | Defines a list of extension classes | Extension classes can also be registered programmatically by calling 'getExtensionRegistry().registerExtension(<Class>, this);'

Example:

```
name: ExampleAddon
version: 1.0
author: matzefratze123
contributors: [TheOnlyRealTGS, Way]
i18n: dynamic

main: com.example.addon.ExampleAddon

commandClasses:
- com.example.addon.AddonCommands

flags:
- com.example.addon.FlagFire

extensions:
- com.example.addon.ExampleExtension
```