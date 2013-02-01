==Building WET==
===About===
The build process allow developers to add new functionality (such as jQuery plugins) to an initial source folder and process these files into a final build folder.  Publishers and developers are also free to add new functionality without using the build process.  However, there are many benefits to adding code to the src folder and building it:
* Automate optimization tasks
* Fewer files, therefore less concurrent HTTP request that slow down mobile devices
* Smaller files for quicker download

===How does it work?===
WET 3.0 components are compiled through a build process, which is run using a variety of ant scripts. The build.xml file on the root is the main ant build file for the project.  In addition, each folder under the src folder has its own build.xml file. The main purpose of the ant script at the root is to run the other ant scripts in the project and clean up existing files.

These additional ant build files in the src folder do a variety of different things depending upon what is included in the folder associated with the build.xml file.  For example, if there is a SASS component in a folder with a build script, a compile.rb script will be run (located in the build folder) to compile SASS code into CSS.

These build files shouldn't have to be changed unless new functionality is added or new directories are included in src folder.  For example, new themes need their own ant scripts as they are seperate entities with many different components.  However, changes to the build are not needed when adding a new jQuery plugin or modifying existing functionality.

[[https://github.com/MaddyDaigle/Wiki_Images/raw/master/wet_files.JPG|right|frame|alt=The "build.xml" file is the main build script and sits on the root.  "Build" is the final build folder, "demos" includes sample web pages and the "src" folder has the initial source files. The "build" folder also includes some other build components, including ruby scripts which are responsible for SASS to CSS conversion.  The "src" folder includes a series of sub folders with their own build scripts.]]

===Running Ant script on the command line===
====Software Requirements====
'''ANT''' - Version 1.8.x Download: http://ant.apache.org/bindownload.cgi 
'''Java SE''' - Version 6+ Download: http://www.oracle.com/technetwork/java/javase/downloads/index.html 

In order to run Ant from within any directory on the command line, you need to set up your environment variables. They can be found under My Computer > Properties > Advanced > Environment Variables. Create two new system variables and call them ANT_HOME and JAVA_HOME. ANT_HOME should point to the directory where ant is located and JAVA_HOME should point to the location of your Java directory.  Append %ANT_HOME %/bin and %JAVA_HOME%/bin to the end of the existing PATH variable.  You can test if ant and java are running properly by typing <code>ant -version</code> and <code>java -version</code> into the command line.  If you get a version number as the output then it has been installed correctly. 

[[https://github.com/MaddyDaigle/Wiki_Images/raw/master/antfun.JPG|right|frame|alt=The "Environment Variables" window where the ANT_Home environment variable is set.  ]]

Run build.xml from the root by navigating to your wet-boew folder and run: > build.cmd.  This will run a series of different ant scripts depending upon what is included in the main build.xml file.   Notice that there are a series of paths in the root build.xml which point to different build.xml files in other nested folders.  These build.xml files are located under each sub-folder in the src folder.

===Running Ant script using Eclipse===

If you’d prefer to use an IDE to run your scripts and view your files, download the "Eclipse IDE for Java EE Developers" as it will have everything you need to run your project. 

====Software Requirements====

'''Eclipse''' - Eclipse IDE for Java EE Developers Download: http://www.eclipse.org/downloads/ 

Open up eclipse and create a new general project. Right click on your project folder in the project explorer window and select "Import". Select General > File System and navigate to the WET folder.  Once imported, you should see all the directories and files the wet project on the left hand side.  Run the build.xml file by right clicking on it and selecting Run As > Ant Build.

[[https://github.com/MaddyDaigle/Wiki_Images/raw/master/eclipsefun.JPG|right|frame|alt=The ant script being run using Eclipse.]]

You can see the progress of the build below your code view in the Console window.  If you cannot see it, select Window > Show View > Console.  This view allows you to debug errors in the build.

===Proxy Issues===

The build will download several files during the first build so those behind restrictive firewalls may encounter issues. See the Ant Proxy manual http://ant.apache.org/manual/proxy.html for further information.

====Autoproxy flag====
The first way to get Ant to work through the proxy is by using the "autoproxy" flag at the command line 
<code>ant -autoproxy</code>

====Passing values through ANT_OPTS====
If the "autoproxy" flag doesn't work, you should try manually setting your proxy information in the ANT_OPTS environmental variable.

* On Windows you can use the build.cmd to set the ANT_OPTS variable: 
<code>build.cmd -Dhttp.proxyHost=PROXY -Dhttp.proxyPort=PORT</code>

====Manually download through the browser====
* If issues are still encountered, you may manually download the required files to their expected location before running Ant. Note that the below versions may change, you may verify the versions required in https://github.com/wet-boew/wet-boew/blob/master/build/build-tasks.properties
1. Download http://jruby.org.s3.amazonaws.com/downloads/1.6.7.2/jruby-complete-1.6.7.2.jar to build/lib

2. Create the folder build/lib/jruby-compiled and copy the gems inside
** Sass - http://production.cf.rubygems.org/gems/sass-3.1.19.gem
** Chunky_png - http://production.cf.rubygems.org/gems/chunky_png-1.2.5.gem
** fssm - http://production.cf.rubygems.org/gems/fssm-0.2.9.gem
** Compass - http://production.cf.rubygems.org/gems/compass-0.12.1.gem