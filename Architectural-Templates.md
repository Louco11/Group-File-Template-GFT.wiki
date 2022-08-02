## This is a plugin for creating a group of files from templates.

[Example](https://github.com/Louco11/ArchitecturalTemplates/tree/master/templates/TestTemplate)

[Plugin](https://plugins.jetbrains.com/plugin/16836-architectural-templates)

`IMPORTANT!!! If, when creating a "Template, Files" or adding a file to templates, there were no changes in the Project Catalog. Then remove the focus from the IDEA and return it back, THE PROBLEM IS UNDERSTANDING !!`

To create an empty template, click on the `"Tools"` -> `"Create New Template"` menu item

![](https://github.com/Louco11/ArchitecturalTemplates/blob/master/screencut/Create%20New%20Empty%20Template.png)

In the Dialog box enter the name of the template

![](https://github.com/Louco11/ArchitecturalTemplates/blob/master/screencut/Dialog%20Create%20Empty%20Template.png)

The plugin will create an empty template at the root of your project.

All templates are stored in the folder `"Your project name"/templates `

![](https://github.com/Louco11/ArchitecturalTemplates/blob/master/screencut/Template%20In%20Tree%20Project.png)

The heart of the template is the Json file Main

![](https://github.com/Louco11/ArchitecturalTemplates/blob/master/screencut/File%20Main.png)

Inside it has a structure
|Key|Value|comment|
|---|-----|-------|
|name| Name Template ||
|description| Description Template ||
|path| Path to Template ||
|param| Variables to insert into the template | list String|
|selectParam| Variables to drop list with values into the template | list object SelectParam|
|addFile| Files to create | list object File|

structure SelectParam
|Key|Value|comment|
|---|-----|-------|
|paramName| Variables to insert into the template||
|paramValue| values | list String|

## param
The parameter is an array of strings. It can be in the File Structure in name and path. And also in the template itself.
It is declared in brackets `{param}`. 


Options after param:
* `[-s]` - snake_case
* `[-C]` - CamelCase 
* `[-c]` - camelCase 
* `[-p]` - point.between.words
* `[-sl]` - slash/between/word
* `[-d]` - dash-between-word


example `{"NewFeature"}[-s]` equals `new_feature`

Example

![](https://github.com/Louco11/ArchitecturalTemplates/blob/master/screencut/ParamExample.png)

![](https://github.com/Louco11/ArchitecturalTemplates/blob/master/screencut/ParamExample2.png)

Default parameter for Java and Kotlin `{package}` and `{pack}` for R.class example `import {pack}.R`

`{time}` = 10:56

`{day}` = 04

`{month}` = 06

`{year}` = 2022

When creating files from a template, the plugin will correct to fill in the parameter fields.

![](https://github.com/Louco11/ArchitecturalTemplates/blob/master/screencut/FillParam.png)

![](https://github.com/Louco11/ArchitecturalTemplates/blob/master/screencut/FillParam2.png)

## File it has a structure
|Key|Value|comment|
|---|-----|-------|
|name|Name when creating a file|You can use Param in the name|
|path|Additional directories for saving| You can use Param in the name. Creates a catalog automatically if it does not exist|
|fileTemplatePath|The name of the template from which the file is created|It must be specified with the extension .tm and you can specify the directory where this file is located|

if fime name empty else creat only directory 

To add resources to android, write the `"res/"` to the parameter `"path"` parameter

To add test to android, write the `"test/"` to the parameter `"path"` parameter

To add file in path project, write the `"~/"` to the parameter `"path"` parameter


# Create Template
To create a file from a template, right-click on the path in which we want to create and select the template we need from the list

![](https://github.com/Louco11/ArchitecturalTemplates/blob/master/screencut/Create%20File%20from%20Template.png)


## Add File In Template
To add a file to the template, right-click on it and select `"Add file in template"`
The plugin will ask you to choose which template you want to add (if there are several of them) and will ask you to rename the file as it will be named in the template.

![](https://github.com/Louco11/ArchitecturalTemplates/blob/master/screencut/addFile1.png)

![](https://github.com/Louco11/ArchitecturalTemplates/blob/master/screencut/addFile2.png)

![](https://github.com/Louco11/ArchitecturalTemplates/blob/master/screencut/addFile3.png)

![](https://github.com/Louco11/ArchitecturalTemplates/blob/master/screencut/addFile4.png)

![](https://github.com/Louco11/ArchitecturalTemplates/blob/master/screencut/addFile5.png)
















