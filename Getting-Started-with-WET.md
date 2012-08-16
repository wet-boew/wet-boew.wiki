# Contents #

# Contents #
***

**[Getting Started with WET](#startwet)**

 * [Overview](#over)

 * [Why WET?](#whywet)

 * [Folder Structure](#folderstruc)

**[Developing for WET](https://github.com/wet-boew/wet-boew/wiki/Developing-for-WET)**

**[Implementing WET](https://github.com/wet-boew/wet-boew/wiki/Implementing-WET)**

***

# <a name="over"/> Overview

Web Experience Toolkit (WET) includes ready-made tools and solutions for building and maintaining innovative websites that are accessible, usable, and interoperable.  Unlike previous versions, WET allows developers to package and optimize their javascript, css and plugins. This final build folder can be used by publishers to style and provide functionality to their websites.

The following documentation will provide new users and contributors to the WET template with the resources needed to create a website using WET.

# <a name="whywet"/> Why WET 3.0?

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

# <a name="maincomponents"/> Main Components

* WET Core Framework - The WET Core Framework includes functionality used in all WET pages. This includes jQuery plugins and CSS, javascript for processing mobile views and external libraries.
* Base CSS - Every WET site uses a series of base CSS classes which are not theme dependant.
* CSS Grid System - The grid system is CSS to style the content of the page using grids. It also includes additional CSS styles for the content area of government of canada websites.
* Theming - Themes are composed of theme-specific stylesheets, images and jQuery.
* Mobile support - WET allows pages to display differently on mobile devices.
* i18n localization system - Language intergration file which translates key words based on the language specified in html lang attribute.

# <a name="folderstruc"/> Folder structure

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