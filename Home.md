## This is a plugin for creating a group of files from templates.

To create an empty template, click on the "Tools" -> "Create New Template" menu item

![](https://github.com/Louco11/ArchitecturalTemplates/blob/master/screencut/Create%20New%20Empty%20Template.png)

In the Dialog box enter the name of the template

![](https://github.com/Louco11/ArchitecturalTemplates/blob/master/screencut/Dialog%20Create%20Empty%20Template.png)

The plugin will create an empty template at the root of your project.

All templates are stored in the folder "Your project name"/templates 

![](https://github.com/Louco11/ArchitecturalTemplates/blob/master/screencut/Template%20In%20Tree%20Project.png)

The heart of the template is the Json file Main

![](https://github.com/Louco11/ArchitecturalTemplates/blob/master/screencut/File%20Main.png)

Inside it has a structure
|Key|Value|
|---|-----|
|name| Name Template |
|description| Description Template |
|path| Path to Template |
|param| Variables to insert into the template |
|addFile| Files to create |

addFile it has a structure
|Key|Value|comment|
|---|-----|-------|
|name|Name when creating a file|You can use Param in the name|
|path|Additional directories for saving| You can use Param in the name. Creates a catalog automatically if it does not exist|
|fileTemplatePath|The name of the template from which the file is created|It must be specified with the extension .tm and you can specify the directory where this file is located|










