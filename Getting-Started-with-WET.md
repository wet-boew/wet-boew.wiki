* [Overview](#overview)

 * [Why WET?](#whywet)

 * [Folder Structure](#folderstruc)

* [Building WET](#buildwet)

 * [About](#about)

 * [How does it work?](#how)

 * [Running Ant script on the command line](#antcommand)

 * [Running Ant script using Eclipse](#anteclipse)

* [Adding New Functionality](#newfunc)

 * [JQuery Plugins](#jqueryplug)

 * [Adding SASS/SSCS](#sass)

 * [Theme Developement](#themedev)

* [Contributing in Git](#contributegit)

 * [Software Requirements](#softgit)

 * [Getting Started](#gitstart)

 * [Fork WET](#forkwet)

 * [Configure Remotes](#configremote)

 * [Commit](#commit)

 * [Contribute to Original Repository](#contorig)

* [Implementing WET](#implementwet)

 * [What you need](#youneed)

 * [Building a Website (example)](#wetexample)

 * [Using JQuery Plugins](#usejquery)

 * [Migrating Pages from WET 2.3 to WET 3](#wet2to3)

***


# <a name="overview"/> Overview

Web Experience Toolkit (WET) includes ready-made tools and solutions for building and maintaining innovative websites that are accessible, usable, and interoperable.  Unlike previous versions, WET allows developers to package and optimize their javascript, css and plugins. This final build folder can be used by publishers to style and provide functionality to their websites.

The following documentation will provide new users and contributors to the WET template with the resources needed to create a website using WET.

## <a name="whywet"/> Why WET 3.0?

WET is a toolkit which includes reusable components that can be used by web professionals to build websites.  WET complies with all the Web Standards, and helps sites that employ it achieve compliance. It is also an open source project which is free to use and contribute to through Git Hub.

**Benefits:**

 * All of the functionalities are accessible through HTML5, and do not require any javascript to implement.
 * Focuses on mobile development
 * Simpler calling system for plugins
 * CSS Standardization and optimization
 * More CMS friendly
 * Provides reusable components
 * Respects accessibility (WCAG 2.0 AA and WAI-ARIA), usability, and interoperability.
 * Reduces costs by consolidating Web tools and solutions.
 * Open source software that is free to use
 * Uses advanced technologies:
  * HTML5, CSS3, jQuery (JavaScript framework);
  * Ever-growing list of open source plugins and widgets.
 * Supports a wide range of layouts and designs 

## <a name="maincomponents"/> Main Components

* WET Core Framework - The WET Core Framework includes functionality used in all WET pages. This includes jQuery plugins and CSS, javascript for processing mobile views and external libraries.
* Base CSS - Every WET site uses a series of base CSS classes which are not theme dependant.
* CSS Grid System - The grid system is CSS to style the content of the page using grids. It also includes additional CSS styles for the content area of government of canada websites.
* Theming - Themes are composed of theme-specific stylesheets, images and jQuery.
* Mobile support - WET allows pages to display differently on mobile devices.
* i18n localization system - Language intergration file which translates key words based on the language specified in html lang attribute.

## <a name="folderstruc"/> Folder structure

The following is an overview of the different directories you will see in the WET project and what their purpose is.

[[https://github.com/MaddyDaigle/Wiki_Images/raw/master/webbuild.jpg|right|frame|alt=The main components of the WET toolkit.]]

**Build** - This directory contains the resulting files/directories created using the WET 3.0 build process see [Building WET](#buildwet). This folder includes most of the code files that a web project using WET will need. (Such as the CSS and jQuery files).  The original contents of build reside in the src folder.
* **Grids:** Includes CSS and images for Grid add-on. CSS files were originally coded in SASS, and then converted to CSS during the build process.
* **Js:** Includes files for JQuery functionality and CSS to style them.
* **Lib:** Contains libraries used as part of the build process. This folder is not necessary for implementation; but is important for WET developement.
* **theme-gcwu-fegc:** The GC Web Usability theme is currently the only theme supported in WET 3.0.  Any files specific to this theme will be built here.
* There may be other folders with theme specific files depending on what's been added to the build.

**Demo** - Sample web pages using the various build components located in the build folder.  You can re-name this folder whatever you want.  This folder will include your html pages.  It may also contain other components which are not part of the build process, such as the include files for the menus.

**Src** - This folder includes the initial files and source code for the WET 3.0 project. The src folder is a structured tree of files with ant scripts and ruby code used to build the project.   Although this folder is used by developers to create the final build folder, it is not used in the final website.  If you are not developing for WET and will only be using existing components, ignore this folder.
* **base:** Some base SASS files to format your website under certain conditions. (different browsers, mobile, etc)  These files are used for all pages, regardless of theme.
* **Grids:** SASS files and images for Grid add-on. This add-on provides users with a series of css styles to use. The SASS is converted to CSS during the build process.  View different ways to use the grid system here: http://wet-boew.github.com/wet-boew/demos/grids/grid-utilities-eng.html
* **Js:** Contains various jQuery files and plugins, in addition to styling for these components.
* **theme-gcwu-fegc:** This is where theme specific code is developed.  The GC web usability theme is made up of both CSS and jQuery.

# <a name="buildwet"/> Building WET

## <a name="about"/> About

The build process allow developers to add new functionality (such as jQuery plugins) to an initial source folder and process these files into a final build folder.  Publishers and developers are also free to add new functionality without using the build process.  However, there are many benefits to adding code to the src folder and building it:

* Cleaner code
* Minimized code
* Less files
* Easy Code conversion (ex:  SASS to CSS)
* Consistency
* Smaller file sizes

## <a name="how"/> How does it work?

WET 3.0 components are compiled through a build process, which is run using a variety of ant scripts. The build.xml file on the root is the main ant build file for the project.  In addition, each folder under the src folder has its own build.xml file. The main purpose of the ant script at the root is to run the other ant scripts in the project and clean up existing files.

These additional ant build files in the src folder do a variety of different things depending upon what is included in the folder associated with the build.xml file.  For example, if there is a SASS component in a folder with a build script, there will also be a compile.rb script which is run through the ant script.  This file is responsible for compiling SASS into CSS.

These build files shouldn't have to be changed unless new functionality is added or new directories are included in src folder.  For example, new themes need their own ant scripts as they are seperate entities with many different components.  However, changes to the build are not needed when adding a new jQuery plugin or modifying existing functionality.

[[https://github.com/MaddyDaigle/Wiki_Images/raw/master/wet_files.JPG|right|frame|alt=This image illustrates the folder structure and the location of the build files.]]

## <a name="antcommand"/> Running Ant script on the command line

### Software Requirements

**ANT** - Version 1.8.x

Download: http://ant.apache.org/bindownload.cgi 

**Java SE** - Version 6+

Download: http://www.oracle.com/technetwork/java/javase/downloads/index.html 

In order to run Ant from within any directory on the command line, you need to set up your environment variables. They can be found under My Computer > Properties > Advanced > Environment Variables. Create two new system variables and call them ANT_HOME and JAVA_HOME. ANT_HOME should point to the directory where ant is located and JAVA_HOME should point to the location of your Java directory.  Append %ANT_HOME %/bin and %JAVA_HOME%/bin to the end of the existing PATH variable.  You can test if ant and java are running properly by typing `ant -version` and `java -version` into the command line.  If you get a version number as the output then it has been installed correctly. 

[[https://github.com/MaddyDaigle/Wiki_Images/raw/master/antfun.JPG|right|frame|alt=The window where the ANT_Home environment variable is being set.]]

Run build.xml from the root by navigating to your wet-boew folder and typing `ant` in the command line.  This will run a series of different ant scripts depending upon what is included in the main build.xml file.   Notice that there are a series of paths in the root build.xml which point to different build.xml files in other nested folders.  These build.xml files are located under each sub-folder in the src folder.

## <a name="anteclipse"/> Running Ant script using Eclipse

If you’d prefer to use an IDE to run your scripts and view your files, download the "Eclipse IDE for Java EE Developers" as it will have everything you need to run your project. 

###Software Requirements

**Eclipse** - Eclipse IDE for Java EE Developers 

Download: http://www.eclipse.org/downloads/ 

Open up eclipse and create a new general project. Right click on your project folder in the project explorer window and select "Import". Select General > File System and navigate to the WET folder.  Once imported, you should see all the directories and files the wet project on the left hand side.  Run the build.xml file by right clicking on it and selecting Run As > Ant Build.

[[https://github.com/MaddyDaigle/Wiki_Images/raw/master/eclipsefun.JPG|right|frame|alt=Ant script being run from Eclipse.]]

You can see the progress of the build below your code view in the Console window.  If you cannot see it, select Window > Show View > Console.  This view allows you to debug errors in the build.

# <a name="newfunc"/> Adding new Functionality

In order to add new functionality, such as a JQuery plugin, you will want to develop within the appropriate src folder and build the finished code with an ant script.

## <a name="jqueryplug"/> jQuery Plugins

### <a name="jquerychange"/> Changes to jQuery Integration

WET 3.0 jQuery integration is different from previous versions.  There are a few major changes to how jQuery is intergrated into WET that developers should be aware of.

1. jQuery is called at the end of the body of an HTML page instead of in the header.  The reason for this is to allow asynchronous loading of PE object.  This means that the plugins are loaded at the same time as the DOM, not after.
2. The new PE object does not employ the progress method call in the head anymore. Everything is handled by the PE file at the bottom of the page.
3. Plugins are called using a class-based system, eliminating the param tag in the header. (ex: `<table class="wet-boew-zebra">`)

**WET 2.3**

```
<script src="../js/lib/jquery.min.js"></script>
<script src="../js/pe-ap.js" id="progressive"></script>
<script>
/* <![CDATA[ */
var params = {
};
PE.progress(params);
/* ]]> */
</script>

</head>
```

**WET 3.0**

```
<script src="../../build/theme-gcwu-fegc/js/theme-min.js"></script>
<script src="../../build/js/settings.js"></script>
<script src="../../build/js/pe-ap-min.js"></script>

</body>
</html>
```
###Creating plugins###

**Note:**  Take a look at the [Using jQuery plugins](#usejquery) section if you need to know how a jQuery plugin is called in a webpage.

To create a new plugin navigate to **src/js/workers** and add your code in a separate .js file.  Make sure to follow the coding conventions used in the other jQuery plugins so your code will properly compile during the build process.  You can view a sample template on the root called **pluginTemplate.js**.  Fortunately, there is already an ant script which will build our plugin.  All you have to do is worry about the plugin file.

You will need to always follow these conventions when creating a jQuery plugin:

1. Begin your code with
```js
(function ($) {	
   var _pe = window.pe || {		
      fn: {}	};
```

2. Specify your plug-in name in `_pe.fn.pluginName`.  This will be the name of your file.  Also the class name you will use to call the plugin is always **wet-boew-_pluginname_**:

3. Run the plugin using `_exec: function (elm) { }`.

4. Finally, end the plugin with the following.
```js
   window.pe = _pe;
   return _pe;
}(jQuery));
```

The following is optional:

* Specify any dependencies.  These are a series of libraries located in src/js/dependencies. (**ex:** `depends: (pe.mobile ? [] : ['metadata', 'easytabs', 'equalheights']),`)
* Include a mobile function if your plugin should run in mobile mode. (**ex:** `mobile: function (elm) {`)

When the plugin is finished, and the project has been built, your plugin will be added to the build folder.  It will reside in \build\js\pe-ap-min.js.  Notice that all plugins in the workers folder have been added to this one file.  However, the code has been minified and variables names have been changed for optimization.

**Note 1: ** You can test your plugin without building the entire project. Simply include the path at the bottom of your html page where the rest of the javascript files are added.  Once you see that it works, start the build process.

**Note 2:** You can still create your own 3rd party plugin that does not depend on the PE object.  You can still creating a plugin and using `$(document).ready(function()` and not cause a conflict in the code.

## <a name="sass"/> Adding SASS/SCSS

### SASS Overview

SASS is a language that is just normal CSS plus some extra features, like variables, nested rules, math, mixins, etc.  SASS needs to be converted into CSS when used on the web, so part of the build process involves converting your SASS into CSS usable in your web project.  In WET, there are different SASS files which style the website depending upon how it is being viewed.  (ex: base-print.scss is for print view while base-ie7.scss includes internet explorer 7 specific styling.)

You can view information about SASS here: http://sass-lang.com/  

### Compass Overview

Compass is a helper library for SASS which is also used in WET. It includes libraries of shared mixins, a package manager to add additional extension libraries, and an executable that can easily convert SASS files into CSS.

To learn more about Compass, visit: http://compass-style.org

### Developing with SASS

When creating new SASS code, make sure to add it in the appropriate directory inside the src folder in the root.  Where to add the SASS depends on what you want to do.  For example, if you would like to add CSS for your jQuery plugins, you will add your files to src/js/sass.

In order to test your code, you may want to compile it from SASS to CSS prior to building since the build process takes some time.  A great tool to do this is Scout, which does not require that you have a working knowledge of Ruby and the command line: http://mhs.github.com/scout-app/

There are a series of different SASS files that are used in the website:

 * **src/base/sass:** The SASS in this folder includes the basic css that is used in any WET site.  It is not template dependant; as all templates include these SASS files. 
 * **src/grids/sass:** This folder includes SASS used for the grid system.
 * **src/js/sass:** jQuery plugin specific SASS files.  The scss files should be seperated into a different file for each plugin.
 * **src/theme-gcwu-fegc/sass:** This folder includes a series of different theme-specific SASS files. The SASS is initially broken up into different files based upon how your website can be viewed.  These files are located in the "includes" folder.

## <a name="themedev"/> Theme Development

Currently there is only one available theme for WET, the GC web usability theme.  The following will detail the steps for creating a new theme in WET.

In order to create a new theme, you will have to add a folder named after your theme to src.  This folder will contain any theme specific components you want to build into your website.

Your new theme should generally follow the theme-gcwu-fegc folder structure which includes folders called images, jquery.mobile, js and sass.  In order to remain consistent, and to modify less of the build script, use these naming conventions.

There are a few different things to add/modify when building a new theme. **Note:** "new-theme" is used below to represent a new theme folder name.

1) The **build.xml in the root** needs to have some additional code to call the build.xml file for your new theme.
  * Simply copy + paste the code from the root build.xml under "---Building GCWU Theme---" into that same file.  
  * Change the comment to reflect the name of your new theme.
  * Add your new theme folder name to the directory path: `<ant dir="${src.dir}/new-theme" antfile="build.xml" target="build" inheritAll="false"/>`
  * Add code to clean up your new theme folder under `<target name="clean-css">` `and <target name="clean">`.  Just copy paste the code used for another theme and change the path to point to your new theme folder.
```
<target name="clean-css">
   <ant dir="${src.dir}/base" target="clean-css" antfile="build.xml" inheritAll="false"/>
   ...
<target name="clean">
   <ant dir="${src.dir}/base" target="clean" antfile="build.xml" inheritAll="false"/>
   ...
```

2) The **build.xml in your theme folder** needs to be created, as well as other build-related files. The easiest way to do this is to copy paste the following from an existing theme, and just edit the files as needed.
 * **build.properties:** Change the build.dir path so that it points to where your theme folder will be located in the build.
 * **build.xml:** 
  * Change `<project name="new-theme" default="default" basedir=".">` to your new theme name.

At this point, your theme folder should have the following files and folders in it:
 * **folders:** images, jquery,mobile, js, sass 
 * **files:** build.properties, build.xml, build.tasks.xml, compile.rb

3) Edit your SASS and jQuery files for your theme.  Use the file names used in existing themes.

**Note:** Remove mobile support deleting the theme.js file under the js folder in your new theme.

# <a name="contributegit"/> Contributing in Git

In order to contribute to the WET project, you will have to use Git to commit your changes.  The following is a short explanation on using Git for this purpose.

## <a name="softgit"/> Software Requirements

**GIT HUB** - An account with GitHub is required.  Also, in order to contribute to the project, you will need to download a Git client.  There are a variety of different options, however, Git Bash is used in this tutorial.

Download: http://git-scm.com/downloads.

## <a name="gitstart"/> Getting Started

Create a user name and password at www.github.com.

 * Open GIT Bash 
 * Set your username and email address: 

`$ git config --global user.name "John Doe"`

`$ git config --global user.email johndoe@example.com`

## <a name="forkwet"/> Fork WET

Forking is essentially making another repository under your user name which is a copy of an existing repository.  If you do not have read + write privileges, this is the first step to contributing to WET.

 * Fork an existing repository by going to the repository page on git hub. In this case, you will want to navigate to: https://github.com/wet-boew/wet-boew.
 * Click on the "Fork" button on the top right. 
  * This will create a copy of the repository on the git website. This repository is under your user name and does not modify the original wet-boew repository if changes are made to it.
  * Notice how the repository your forked was called wet-boew/wet-boew? Your repository is called "yourusername"/wet-boew. 
 * Clone the project on your local machine to work on the project.  This will copy all the files folders to your local machine.

`$ git clone git@github.com:yourusername/projectname.git`

## <a name="configremote"/> Configure Remotes

A remote is a repository stored on another computer, in this case on GitHub’s server. 

When we clone a project, a default remote called "origin" is created which points to YOUR fork on GitHub (not the original repository). 

It is important to point back to the original wet-boew repository by adding a new remote. (This remote is usually named "upstream", but you can call it whatever you want.) This will allow you to fetch the changes made to the original repository and add them to your fork.

`$ git remote add upstream git://github.com/wet-boew/wet-boew.git`

Get all of the changes to the wet repository and add them to your local machine using fetch and merge.  You will likely have to fix any merge conflicts.

`$ git fetch upstream`

"Add merge stuff"

###Remove a remote

`$ git remote rm upstream`

## <a name="commit"/> Commit

A commit is essentially a snapshot of all the files in your project at a particular point in time. It is done locally, where you have stored your files, not on your GitHib repository. 

First "add" the files you want to capture in your commit.

`$ git add fileorfolder`

Then commit your changes and add a message.

`$ git commit -m " Whatever message you want to add "`

**Note:** Use `$ git add .` to add everything. 

## <a name="contorig"/> Contribute to Original Repository
    
If you are hoping to contribute back to the original forked repository (wet-boew/wet-boew), you can send the original author a pull request.

 * Navigate to your fork of the original repository on GitHub ("your user name"/wet-boew)
 * Make sure that it is updated with all the content you'd like to add to the original repository. 
 * Click on the **Pull Request** button on the top right of the page and send your request. 

If your request is accepted, your changes will be merged with the WET repository on Git Hub.

# <a name="implementwet"/> Implementing WET

This section is for people who are using WET for their websites.  The following is a short overview of the components that need to be included in order to have a working web page using the GC web usability template.

## <a name="youneed"/> What you need

The following are the only two folders you need to take from the WET project:

 * The **build folder** includes the different components used to create a WET page.  Files in this folder should not be changed; as they has been compiled specifically though a build process. 
 * The **demos folder** includes the html files for the website.  It does not have to be named "demos".  Currently, this folder includes a series of sample files showing WET functionality.  You won't need any of this for your website.

## <a name="wetexample"/> Creating a WET site (example)

1. Remove all of the files and folders from the "demos" folder except for:
 * index-eng.html
 * index-fra.html
 * theme-gcwu-fegc
 * includes
2. Rename the "demos" folder whatever you want.
3. Open theme-gcwu-fegc and remove all files except cont-secnav1-eng.html and cont-secnav1-fra.html. (**Note:**  You will have a lot more files here as you develop your website; but only two will be used in this example).
4. Open cont-secnav1-eng.html using any web editor.  Notice where the style sheets and jQuery files are being called.  The .js files are now all included at the bottom of the page.  All of these components are located in the build folder.  These should not be changed, however, you can add your own style sheets as well.
 * Note:  The paths to the style sheets and jQuery will have to be changed depending upon where it's located in the folder structure.  Keep this in mind as you develop.
5. Edit the metadata, page title, and content area.
6. Edit the menu bar located under `<nav role="navigation">`. Change the link text and adding hyperlinks for the seven list items that represent the horizontal menu bar at the top of the page. You can add an remove list items as necessary, however, there is a limit to how much space the top menu bar has. 
7. The extended bar that displays when the mouse hovers over the horizontal menu bar is included in the code here: `<ul class="mb-menu" data-ajax-replace="../includes/menu-eng.inc">`.  You can edit the menu-eng.inc file to include whatever links you like.

**You now have a working WET web page!**

## <a name="usejquery"/> Using jQuery plugins

Plugins are now created using a class-based system. In order to use a plugin in your html, just call the plugin using a class named **wet-boew-_pluginname_**.  For example, to use the zebra plugin, your table tag must include a class with the name "wet-boew-zebra": `<table class="wet-boew-zebra">`.  Plugins have a series of different classes that can be used to style and change the functionality.  View the sample pages in the demos folder to see how different plugins and functionality can be applied in your website.

View http://wet-boew.github.com/wet-boew/demos/index-eng.html for a list of examples of plugins and how to use them.

## <a name="wet2to3"/> Migrating Pages from WET 2.3 to WET 3

There are a a variety of differences in the HTML for a page using WET 2.3 and a WET 3 page.  When migrating a page from version 2.3 to 3, be aware of these changes and implement them in your code.

### HTML Tag

WET 3.0 uses IE conditional statements which change the classes in the html tag based on what browser is viewing the page.

_WET 2.3_

```html
<html lang="en">
```

_WET 3.0_

```html
<!--[if IE 7]> <html lang="en" class="no-js ie7"> <![endif]-->
<!--[if IE 8]> <html lang="en" class="no-js ie8"> <![endif]-->
<!--[if gt IE 8]><!-->
<html lang="en" class="no-js">
<!--<![endif]-->
```

### Viewport Metadata

WET 3.0 has an extra metadata for the viewport.

_WET 3.0_

```html
<meta name="viewport" content="width=device-width, initial-scale=1" />
```

### JQuery Loading

JQuery is loaded differently in WET 3.  See   * [Changes to JQuery Integration](#jquerychange) for more information.

### Stylesheet Loading

Stylesheets are still loaded using conditional statements, however, in the newer version of WET, there are only two statements.  Stylesheets are now loaded based on whether the browser is less than or equal to IE 8, or greater than IE 8 (which also includes browsers that are not IE).

_WET 2.3_

```html
<link href="../css/base.css" rel="stylesheet" />
<!--[if IE 6]><![endif]-->
<!--[if IE 8]><link href="../css/base-ie8.css" rel="stylesheet" /><![endif]-->
<!--[if IE 7]><link href="../css/base-ie7.css" rel="stylesheet" /><![endif]-->
<!--[if lte IE 6]><link href="../css/base-ie6.css" rel="stylesheet" /><![endif]-->
<!-- CSSStart -->
<link href="css/theme-clf2-nsi2.css" rel="stylesheet" />
<!--[if IE 7]><link href="css/theme-clf2-nsi2-ie7.css" rel="stylesheet" /><![endif]-->
<!--[if lte IE 6]><link href="css/theme-clf2-nsi2-ie6.css" rel="stylesheet" /><![endif]-->
<!-- CSSEnd -->
```

_WET 3.0_

```html
<!--[if lte IE 8]>
<script src="../../build/js/polyfills/html5shiv-min.js"></script>
<link rel="stylesheet" href="../../build/grids/css/util-ie-min.css" />
<link rel="stylesheet" href="../../build/js/css/pe-ap-ie-min.css" />
<link rel="stylesheet" href="../../build/theme-gcwu-fegc/css/theme-ie-min.css" />
<![endif]-->
<!--[if gt IE 8]><!-->
<link rel="stylesheet" href="../../build/grids/css/util-min.css" />
<link rel="stylesheet" href="../../build/js/css/pe-ap-min.css" />
<link rel="stylesheet" href="../../build/theme-gcwu-fegc/css/theme-min.css" />
<!--<![endif]-->
```

### Class Names

Most of the class names are different in this version of WET.  The following is a list of the most common changes:

 * "cn" is often changed to either wb or gcwu.  "wb" stands for the Web Usability theme, and will change based on what theme is currently being used.  Once the CLF2 theme is available, if it is being used, these class names will be prefaced with "cn" again. "gcwu" stands for government of Canada and will always remain this way, regardless of theme.
_WET 2.3_
```
<ul id="cn-tphp">
<li id="cn-sh-link-1"><a href="#cn-cont">Skip to main content</a></li>
<li id="cn-sh-link-2"><a href="#cn-nav">Skip to side navigation</a></li>
```
and
```
<div id="cn-bcrumb"><h2>Breadcrumb trail</h2>
```
_WET 3.0_
```
<ul id="wb-tphp">
<li id="wb-skip1"><a href="#wb-cont">Skip to main content</a></li>
<li id="wb-skip2"><a href="#wb-nav">Skip to footer</a></li>
```
and
```
<div id="gcwu-bc"><h2>Breadcrumb trail</h2>
```

 * Longer class names have been shortened.
_WET 2.3_
```html
<body>
<div id="cn-body-inner-1col">
```
_WET 3.0_
```html
<body>
<div id="wb-body">
```

### Mobile Support

Although there isn't any code to change in the HTML for mobile support (what I've mentioned above will take care of that), be aware of WET's new support for mobile.  Since WET 3 switches to mobile view based on page size, this is easy to test on a desktop.  Open up any browser aside from IE and resize your page horizontally so that it's smaller than the content area.  The page should change to mobile view.

[[https://github.com/MaddyDaigle/Wiki_Images/raw/master/mobileview.JPG|right|frame|alt=Image of the mobile view for the GC Web Usability template.]]

### Browser Support

WET 3.0 uses polyfills, which are essentially a way to automatically properly display pages using any broswer.  It provides functionality that isn't natively available in a web browser.  For example, polyfills will solve the issue of HTML5 tags that don't work natively on some browsers by loading javascript to mimic that functionality.  This means that when coding a page, you don't have to worry about certain tags not working on different browsers.