# Contents #

# Contents #
***

* [Overview](#overview)

 * [Why WET?](#whywet)

 * [Folder Structure](#folderstruc)

* [Developing for WET](#developwet)

 * [Building WET](#buildwet)

 * [Adding New Functionality](#newfunc)

 * [Contributing in Git](#contributegit)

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

 * "cn" is often changed to either wb or gcwu.  "wb" stands for WET/BOEW, and should remain the same regardless of theme.  Gcwu is a prefix used to define sections from the GC Web Usability Theme. Themes should use prefixes to avoid conflict with non WET CSS.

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