# Overview

Web Experience Toolkit (WET) includes reusable components for building and maintaining innovative Web sites that are accessible, usable, and interoperable. These reusable components are open source software and free for use by departments and external Web communities.

WET 3.0 allows developers to process the final build folder using ant scripts which compress, move, concatenate and modify code.  This final build folder can be used by publishers to style and provide functionality to their websites.

The following documentation will provide new users and contributors to the WET template with the resources needed.

# Folder structure

**Build** - The final "build" of the web project.  Includes all of the base files that the web project will need (css, js, etc)

**Demo** - Examples of pages using all the build components.  You can name this whatever you want.

**Src** - The initial files and source code for the project. Structured tree of files with ant scripts. Code is not yet merged or compressed.

# Building the "Build" folder

## Software Requirements

**ANT** - Version 1.8.x

**Java SE** - Version 6+

**(optional)Eclipse**

**GIT BASH**

COMMAND LINE: Set up your environment variables to run ANT on the command line.  ANT_HOME should point to the directory where ant is located and JAVA_HOME should point to your Java directory.  Append ANT_HOME and JAVA_HOME to your PATH variable.

Run build.xml from the root.  This will run a series of different ant scripts depending upon what you want included in your final build folder.

Documentation on how to build wet from a first-time user perspective.

More to come!