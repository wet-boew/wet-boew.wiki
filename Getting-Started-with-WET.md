[[_TOC_]]


###Table of Contents
* [Overview](#overview)

* [Why WET?](#whywet)

* [Directory Structure](#directorystructure)

* [What Next?](#whatnext)
    + [Using Github for WET](https://github.com/wet-boew/wet-boew/wiki/Using-Github-for-WET)
    + [Implementing WET](https://github.com/wet-boew/wet-boew/wiki/Implementing-WET)
    + [Developing for WET](https://github.com/wet-boew/wet-boew/wiki/Developing-for-WET)


---

## <a name="overview"/> Overview

Web Experience Toolkit (WET) includes ready-made tools and solutions for building and maintaining innovative websites that are accessible, usable, and interoperable.  Unlike previous versions, WET allows developers to package and optimize their javascript, css and plugins. This final build folder can be used by publishers to style and provide functionality to their websites.

The following documentation will provide new users and contributors to the WET template with the resources needed to create a website using WET.

## <a name="whywet"/> Why WET 3.0?

WET is a toolkit which includes reusable components that can be used by web professionals to build websites.  WET complies with the [Web Standards](http://www.tbs-sct.gc.ca/ws-nw/index-eng.asp) released by the Government of Canada, and helps sites that employ it achieve compliance. It is also an open source project which is free to use and contribute to through Git Hub.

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

## <a name="directorystructure"/> Directory Structure

The following is an overview of the different directories contained in the WET project and their purpose.

[[https://github.com/MaddyDaigle/Wiki_Images/raw/master/webbuild.jpg|right|frame|alt=The main components of the WET toolkit.]]

**build** - This directory contains the everything required to implement WET on a website, including a variety of different components such as plugins, css and themes. 
* **grids:** Includes CSS and images included in the grid system. 
* **js:** Includes files for JQuery functionality, plugins and the CSS used to style them.
* **lib:** Contains libraries used as part of the build process. **Not required for implementation.**
* **theme-gcwu-fegc:** This is the GC Web Usability theme, designed for all external facing government of Canada websites. 
* **theme-gcwu-intranet:** This is the GC Web Usability Intranet theme, designed for all internal facing government of Canada websites.

**demo** - This folder contains the working examples for all WET features, components and plug-ins.

**docs** - This folder contains the website used WET documentation and can be accessed [here](http://wet-boew.github.com/wet-boew/demos/index-eng.html).

**src** - This folder includes the initial files and source code for the WET 3.0 project and is used solely for WET development. The build folder is built from code contained in this folder.

**test** - This folder is used for testing purposes by the developers of WET.

## <a name="whatnext"/> What Next?

Now that you know a little bit about the WET, see the following pages for information on how to use and contribute to WET:

* **[Using Github for WET](https://github.com/wet-boew/wet-boew/wiki/Using-Github-for-WET)** - This page contains information on how to used Github to work with WET.

* **[Implementing WET](https://github.com/wet-boew/wet-boew/wiki/Implementing-WET)** - This page contains the information necessary to implement WET on your website.

* **[Developing for WET](https://github.com/wet-boew/wet-boew/wiki/Developing-for-WET)** - This page explains how WET works and has all the necessary information to contribute your own plugin or feature to WET.