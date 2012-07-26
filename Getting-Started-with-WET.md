* [Overview](#overview)

* [Folder Structure](#folderstruc)

* [Building the WET template](#buildwet)

 * [About](#about)

 * [Software Requirements](#softrequire)

 * [Running Ant script on the command line](#antcommand)

 * [Running Ant script using Eclipse](#anteclipse)

* [Adding New Functionality](#newfunc)

 * [JQuery Plugins](#jqueryplug)

 * [Adding SASS/SSCS](#sass)

* [Contributing in Git](#contributegit)

 * [Getting Started](#gitstart)

 * [Fork WET](#forkwet)

 * [Configure Remotes](#configremote)

 * [Commit](#commit)

 * [Contribute to Original Repository](#contorig)

***


# <a name="overview"/> Overview

WET 3.0 allows developers to process code into a final build folder using ant scripts which compress, move, concatenate and modify code.  This final build folder can be used by publishers to style and provide functionality to their websites.
The following documentation will provide new users and contributors to the WET template with the resources needed to create a website with WET.

## Why WET 3.0?

 * Focuses on mobile development
 * Simpler calling system for plugins
 * CSS Standardization and optimization
 * More CMS friendly 

# <a name="folderstruc"/> Folder structure

**Build** - This directory contains the resulting files/directories created using the WET 3.0 build process. This folder includes most of the code files that a web project using WET will need. (Such as the css and javascript files).  The original contents of build reside in the src folder.
* **Grids:** Includes CSS and images for Grid add-on. CSS files were originally coded in SASS, and then converted to CSS during the build process.
* **Js:** Includes Javascript files used in your webpage.
* **Lib:** Contains jar files used as part of the build process.  These shouldn’t be uploaded to your server with your final website.  Keep them where they are just in case you decide to build your project again.
* **theme-gcwu-fegc:** Currently the only theme supported in WET 3.0.  If you have any theme specific files, this is where they will be built.
* There may be other folders with theme specific files depending on what's been added to the build.

**Demo** - Sample web pages using various build components located in the build folder.  You can name this folder whatever you want.  This folder will include your html pages.  It may also contain other components which are not part of the build process.

**Src** - This folder includes the initial files and source code for the WET 3.0 project. The src folder is a structured tree of files with ant scripts and ruby code used to build the project.   Although this folder is used to create the final build folder, it is not used in your website.
* **base:** Some base SASS files to format your website under certain conditions. (different browsers, mobile, etc)
* **Grids:** SASS files and images for Grid add-on. The SASS is converted to CSS during the build process.
* **Js:** Contains various JQuery files and plugins.
* **theme-gcwu-fegc:** This is where theme specific code is developed.  The GC web usability theme is made up of both CSS and JQuery.
