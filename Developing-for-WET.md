# Contents #
# Contents #

***

**[Getting Started with WET](https://github.com/wet-boew/wet-boew/wiki/Getting-Started-with-WET)**

**[Developing for WET](#developwet)**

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

**[Implementing WET](https://github.com/wet-boew/wet-boew/wiki/Implementing-WET)**

***

# <a name="folders"/> Folders Structure (For Developers)

**root**

The most important file to note in the root is the build.xml file.  This is what you will run to build the project. See [Building WET](#buildwet).

**build**

This directory contains the resulting files/directories created using the WET 3.0 build process. This folder includes most of the code files that a web project using WET will need. (Such as the CSS and jQuery files). The original contents of build reside in the src folder.  This folder includes the components used to build a WET website.

* Grids: Includes CSS and images for Grid system. CSS files were originally coded in SASS, and then converted to CSS during the build process.
* Js: Includes files for JQuery functionality and CSS to style them.
* Lib: Contains libraries used as part of the build process. This folder is not necessary for implementation; but is important for WET developement.
* theme-gcwu-fegc: The GC Web Usability theme is currently the only theme supported in WET 3.0. Any files specific to this theme will be built here.
* Ruby build scripts: Responsible for SASS to CSS conversion during the build process.

**src**

This folder includes the initial files and source code for the WET 3.0 project. The src folder is a structured tree of files with ant scripts used to build the project.   Although this folder is used by developers to create the final build folder, it is not used in the final website.  
* **base:** Some base SASS files to format your website under certain conditions. (different browsers, mobile, etc)  These files are used for all pages, regardless of theme.
* **Grids:** SASS files and images for Grid add-on. This add-on provides users with a series of css styles to use. The SASS is converted to CSS during the build process.  View different ways to use the grid system here: http://wet-boew.github.com/wet-boew/demos/grids/grid-utilities-eng.html
* **Js:** Contains the Javascript Framework which includes plugins, libraries and polyfills.
* **theme-gcwu-fegc:** This is where theme specific code is developed.  The GC web usability theme is made up of both CSS and jQuery.

# <a name="buildwet"/> Building WET

## <a name="about"/> About

The build process allow developers to add new functionality (such as jQuery plugins) to an initial source folder and process these files into a final build folder.  Publishers and developers are also free to add new functionality without using the build process.  However, there are many benefits to adding code to the src folder and building it:

 * Automate optimization tasks
 * Fewer files, therefore less concurrent HTTP request that slow down mobile devices
 * Smaller files for quicker download

## <a name="how"/> How does it work?

WET 3.0 components are compiled through a build process, which is run using a variety of ant scripts. The build.xml file on the root is the main ant build file for the project.  In addition, each folder under the src folder has its own build.xml file. The main purpose of the ant script at the root is to run the other ant scripts in the project and clean up existing files.

These additional ant build files in the src folder do a variety of different things depending upon what is included in the folder associated with the build.xml file.  For example, if there is a SASS component in a folder with a build script, a compile.rb script will be run (located in the build folder) to compile SASS code into CSS.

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

Run build.xml from the root by navigating to your wet-boew folder and run: > build.cmd.  This will run a series of different ant scripts depending upon what is included in the main build.xml file.   Notice that there are a series of paths in the root build.xml which point to different build.xml files in other nested folders.  These build.xml files are located under each sub-folder in the src folder.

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

SASS is an extension to the CSS format that adds extra feature like variables, nested rules, math, mixins, etc.  SASS needs to be converted into CSS when used on the web, so part of the build process involves converting your SASS into CSS usable in your web project.  In WET, there are different SASS files which style the website depending upon how it is being viewed.  (ex: base-print.scss is for print view while base-ie7.scss includes internet explorer 7 specific styling.)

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

[[https://github.com/MaddyDaigle/Wiki_Images/raw/master/git_explain.JPG|right|frame|alt=Commiting your work to the wet-boew repository.]]

Create a user name and password at www.github.com.

 * Open GIT Bash 
 * Set your username and email address: 

`$ git config --global user.name "John Doe"`

`$ git config --global user.email johndoe@example.com`

## <a name="forkwet"/> Fork WET

Forking is copying an existing repository to another repository under your user name.  If you do not have read + write privileges, this is the first step to contributing to WET.

[[https://github.com/MaddyDaigle/Wiki_Images/raw/master/git-readonly.JPG|right|frame|alt=Notice that you only have privileges to read from the wet-boew repository, not write to it.]]

 * Fork an existing repository by going to the repository page on git hub. In this case, you will want to navigate to: https://github.com/wet-boew/wet-boew.
 * Click on the "Fork" button on the top right. 
  * This will create a copy of the repository on the git website. This repository is under your user name and does not modify the original wet-boew repository if changes are made to it.
  * Notice how the repository your forked was called wet-boew/wet-boew? Your repository is called "yourusername"/wet-boew. 

[[https://github.com/MaddyDaigle/Wiki_Images/raw/master/git-forkrepo.JPG|right|frame|alt=Your repository will mention where it is forked from.]]

 * Clone the project on your local machine to work on the project.  This will copy all the files folders to your local machine.

`$ git clone https://github.com/"yourusername"/wet-boew.git`

**Important:** Whenever you want to make changes to a repository located on your computer (in this case your wet-boew clone), navigate to it using:

`$ cd "repository name"`

## <a name="configremote"/> Configure Remotes

A remote is a repository stored on another computer, in this case on GitHub’s server. 

When we clone a project, a default remote called "origin" is automatically created which points to YOUR fork on GitHub (not the original repository). 

It is important to point back to the original wet-boew repository by adding a new remote. (This remote is usually named "upstream", but you can call it whatever you want.) This will allow you to fetch the changes made to the original repository and add them to your fork.

`$ git remote add upstream git://github.com/wet-boew/wet-boew.git`

[[https://github.com/MaddyDaigle/Wiki_Images/raw/master/git-remotes.JPG|right|frame|alt=A remote is a pointer to a repository on git hub.]]

Get all of the changes to the wet repository and add them to your local machine using fetch and merge.  The pull command does just that;  it fetches the files and folders in the original wet-boew repository and attempts to merge it with the copy on your computer.  You may have to fix any merge conflicts if they appear.

`$ git pull upstream`

###Remove a remote

`$ git remote rm upstream`

## <a name="commit"/> Commit

A commit is essentially a snapshot of all the files in your project at a particular point in time. It is done locally, where you have stored your files, **not** on your GitHib repository. This means that you won't see any changes online - until you perform a [push](#pushfork).

First "add" the files you want to capture in your commit.

`$ git add fileorfolder`

**Note:** Use `$ git add .` to add everything. 

Then commit your changes and add a message.

`$ git commit -m " Whatever message you want to add "`

## <a name="pushfork"/> Push to your fork

* You must Push your changes from your local machine to your repository on GitHub's servers. Remember that "origin" is the remote that points to your forked repository on GitHub. 

* “Master” is the branch name. You can create multiple branches, but the default is master. More on that later. 

`$ git push -u origin master`

Remember that this push will update your fork of the original repository on GitHub, **NOT** the original repository itself.  

## <a name="contorig"/> Contribute to Original Repository

In order to contribute back to the original repository (in this case wet-boew/wet-boew), you have to request that someone with read-write access to wet-boew/wet-boew take what you have in your fork and add it to their repository.  This means that they will be performing a **PULL** (fetch and merge) of your forked repository.
In order to inform the wet-boew/wet-boew group to add your files from the fork, you can send the original author a pull request.  A pull request is simply a notice asking them to pull from your fork.

[[https://github.com/MaddyDaigle/Wiki_Images/raw/master/git-pullrequest.JPG|right|frame|alt=The pull request process.]]

 * Navigate to your fork of the original repository on GitHub ("your user name"/wet-boew)
 * Make sure that it is updated with all the content you'd like to add to the original repository. 
 * Click on the **Pull Request** button on the top right of the page and send your request. 

If your request is accepted, your changes will be merged with the WET repository on Git Hub.