## Setting up an Ionic/Cordova development system on Windows 10
In this example, we're setting up an Ionic / Cordova development system on a fresh Windows 10 'Express' install, on Oracle Virtual Box, running on a MacPro, High Sierra. We've installed the Oracle VirtualBox Guest Additions Image. Plus an automatic update. Meh.

## Got a Mac?

You can the same installation order as we have below, but take a look at some of the differences you're likely to encounter [here](https://github.com/AliceDigitalLabs/SupportingLiveProjects_2018/wiki/Ionic-and-Cordova-on-Win-10:-Mac-Supplemental)



## Prerequisites
* **We've installed Chrome Browser, and made it the default browser.**

* **We've installed GitHub Desktop for access to GitHub repos**

## Goals
The goal of this example is to be able to install [LittleList](https://github.com/aliceliveprojects/little_list) on an Android device.

## Limitations


## Background to Ionic
First, have a look at [Ionic Framework, what it's for and where it fits](https://ionicframework.com/docs/v1/guide/preface.html).

OK? Now we'll start on the installation. We're using the documentation for [installing Ionic Framework V1](https://ionicframework.com/docs/v1/guide/installation.html)
Since we're installing on Windows, take a look at the 'Windows note on Java, And and Android'. You don't need to do anything yet, but have it in the back of your mind as we're doing things.

## Here We Go

### Install the Java JDK

#### Install to C:\java
Install the most recent [Java 8 JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) (NOT just the JRE), JDK 9 is NOT currently (2017.12) supported by Cordova. 

We like to install to path which DON'T have spaces in their folder names. 
The installation likes to put things in `C:\Program Files\` We don't like that, because it messes up command-line stuff -  you have to remember to put all paths in quotes. Ugh.

Install the Java Development Kit (JDK) to:

```bash
C:\java\jdk1.8.0_202
```

and the Java Runtime Environment (JRE) to: 
```bash
C:\java\jre1.8.0_202
``` 

#### Create environment variables

Use the Windows 10 utility to set environment variables:
   1. go to the start bar, and search for 'environment'. 
   1. choose to set environment variable for your user account.
   1. create the environment variable **JAVA_HOME**:
   1. set the value to the root folder where the Java JDK was installed.
      * in this case: `C:\java\jdk1.8.0_202`
   1. change the environment variable **PATH**:
      * in this case, add `%JAVA_HOME%\bin`

#### Check the environment variables

Use the Windows Command Prompt utility to check.

Go to the start bar, and search for `cmd`.  
Choose 'Command Prompt'.  
In the Command Prompt, type
   ```bash
   echo %PATH%
   ```
   and
   ```bash
   echo %JAVA_HOME%
   ```
Check the values are as you expect.
Type
   ```bash
   java -version
   ```
   You should get something like:
   ```
java version "1.8.0_202"
Java(TM) SE Runtime Environment (build 1.8.0_202-b08)
Java HotSpot(TM) 64-Bit Server VM (build 25.202-b08, mixed mode)
   ```

### Apache Ant

#### Installation
1. Download the .zip from [here](http://ant.apache.org/bindownload.cgi).
   * you can install the 1.10.x, because we just installed Java8
1. Extract the .zip
1. Move the top folder in the zip to `c:\` 
1. Update your PATH to include the bin folder in that folder. 
   * For example
     ```bash
     C:\apache-ant-1.10.5\bin
     ```
1. Add the environment variable `ANT_HOME`, to be the root folder of the installation
   * For example
      ```bash
      C:\apache-ant-1.10.5
      ```
   
#### Check
Type the following into a command prompt:
```bash
ant -version
```

You should get something like:
```
Apache Ant(TM) version 1.10.5 compiled on July 10 2018
```

If you don't:

1. Check that you don't have a space between entries in in your PATH variable. Each entry should begin directly after the ';'
1. Close the CMD window, and use a new one. CMD loads its environment variables at the start, and does not update them when you change them.


### Gradle

#### Installation
1. Download the .zip from [here](https://gradle.org/next-steps/?version=5.6.2&format=bin).
   * you can install, because we just installed Java8
1. Extract the .zip
1. Create the folder `c:\gradle`
1. Move the top folder in the zip into this folder. 
   * So you have, for example
     ```bash
     c:\gradle\gradle-5.6.2
     ```
1. Update your PATH to include the bin folder in that folder. 
   * For example
     ```bash
     c:\gradle\gradle-5.6.2\bin
     ```

   
#### Check
Type the following into a command prompt:
```bash
gradle -version
```

You should get something like (this is from my older gradle 4.1 installation):
```
------------------------------------------------------------
Gradle 4.1
------------------------------------------------------------

Build time:   2017-08-07 14:38:48 UTC
Revision:     941559e020f6c357ebb08d5c67acdb858a3defc2

Groovy:       2.4.11
Ant:          Apache Ant(TM) version 1.9.6 compiled on June 29 2015
JVM:          1.8.0_65 (Oracle Corporation 25.65-b01)
OS:           Mac OS X 10.14.5 x86_64

```

If you don't:

1. Check that you don't have a space between entries in in your PATH variable. Each entry should begin directly after the ';'
1. Close the CMD window, and use a new one. CMD loads its environment variables at the start, and does not update them when you change them.


### Android Studio
Google used to distribute its SDK tools independently of the IDE. But now it doesn't. Now you have to have all of it.
#### Installation
1. Download from [here](https://developer.android.com/studio/)
1. Run the downloaded .exe
1. When prompted, install to:
   ```
   C:\android\android_studio
   ```
   ... it avoids having spaces in the path.
1. Once installed, allow Android Studio to run, and let it install its default set of tools and SDKs.

#### **Use Android's SDK Manager to choose the correct SDK**
Our target SDK for Little List is Lollipop (5.1)

1. Fire-up Android Studio
1. On the front page, you'll see a 'gear' icon, with the label 'configure'. Press this, and choose 'SDK Manager from the drop-down'
1. In the SDK Manager, you can see a list of all the SDKs available. 
1. DESELECT the default SDK
1. SELECT 5.1 Lollipop
1. Choose to Apply these changes.
1. You will be presented with a choice to ACCEPT the licenses. Accept the licenses.
1. Allow the SDK to install (takes a while!)

### Node.JS
#### Installation
1. Download the LTS version of Node.JS, from [here](https://nodejs.org/en/)
1. Run the installer
1. Install to 
   ```bash
   c:\nodejs
   ```
   ... it avoids having spaces in the path
1. installation of node, npm and setting environment variables should be sorted for you by the installer
#### Check
1. In a new command prompt, type the following:
   ```bash
   npm --version
   ```
   you should get:
   ```bash
   6.4.1
   ```
1. and then type:

   ```bash
   node --version
   ```
   You should get: 
   ```bash
   v10.15.0
   ```
1. if you've installed a version of NodeJS >= 10 then type:
   ```
    npm install natives
   ```
### Python
You'll need to install Python 2.7, so that npm can build some dependencies of your project.
#### Installation

1. In a browser, go to: https://www.python.org/downloads/. Find the latest 2.7 release. Ours is [2.7.15](https://www.python.org/downloads/release/python-2715/). Download it.
1. The python MSI should take care of the installation for you, and will install to:
   ```bash
   C:\Python27
   ```
1. Once downloaded, add this to your PATH environment variable.

#### Check
In a new Command Prompt, type:
```bash
python --version
```
you should get something like:
```
Python 2.7.15
```
   
### MS Build Tools
Some NodeJS dependencies require a native build of components from C source code. MSBuild tools need to be installed to do this. 
If you have MS Visual Studio installed, you **may** this step. **However**, there is a dependency on version 2.0 of the MS Build tools, which will produce errors when building **sass**. If this happens, return to this step and give it a try.

#### Installation

1. In the Windows 10 search bar, type cmd
1. On the suggestion 'Command Prompt', right click, and choose 'As Administrator'
1. In the new Command Prompt, run the following command
   ```
   npm install --global --production windows-build-tools
   ```
1. The result will spawn several MS Visual Studio installers (check the task manager), which will install all necessary build tools.
1. It takes about 10 minutes to complete, and the output is a bit ambiguous, but it will finish with the following: 
```bash
---------- Visual Studio Build Tools ----------
2019-01-22T15:23:00 : Verbose : Calling SetupEngine.Installer.EvaluateInstallParameters. [channelId: VisualStudio.15.Release, productId: Microsoft.VisualStudio.Product.BuildTools, installationPath: 'C:\Program Files (x86)\Microsoft Visual Studio\2017\BuildTools', languages: 'en-US' selectedPackageReferences.length: 13]
---------- Visual Studio Build Tools ----------
Successfully installed Visual Studio Build Tools.
------------------- Python --------------------
Python 2.7.15 is already installed, not installing again.

Now configuring the Visual Studio Build Tools..

All done!
 
+ windows-build-tools@5.1.0
added 145 packages from 98 contributors in 1031.859s
```
More information [here](https://www.npmjs.com/package/windows-build-tools). 

### Ionic and Cordova

We're nearly there - Cordova is the part of the tool-chain which creates native mobile apps to hold a webview. This houses the cross-platform javascript. Cordova is also responsible for managing and building platform-specific plugins, which add functionality and make it available via browser extensions.

#### Installation
1. In a new Command Prompt, type the following
   ```bash
   npm install -g cordova
   ```
1. Now type:
   ```bash
   npm install -g ionic
   ```
1. you will need to add the ionic v1 toolkit  package to the ionic CLI:
(little_list is an ionic v1 project (yes, we're still using ionic v1 and angularjs. BECAUSE.))
At the Command Prompt, type:
   ```
   npm i -D @ionic/v1-toolkit
   ```
#### Check
1. In the command prompt, type the following:
   ```
   ionic --version
   ```
   you should get a response like:
   ```
   4.8.0
   ```
1. In the command prompt, type the following:
   ```
   cordova --version
   ```
   you should get a response like:
   ```cmd
   ? May Cordova anonymously report usage statistics to improve the tool over time? No
   
   You have been opted out of telemetry. To change this, run: cordova telemetry on.
   8.1.2 (cordova-lib@8.1.1)
   ```


### Source code
Now we'll clone the projects we want to use.

#### Clone LittleList

1. Run GitHub Desktop. Check you are signed-in.
1. In the Chrome browser, go to:
   ```bash
   https://github.com/aliceliveprojects/little_list
   ```
1. On this page, you'll see the 'code' tab. Click on it.
1. Now you'll see the  'Clone or Download' button. Click on it.
1. Choose the option to add the URL to the clip-board.
1. In Github Desktop, choose 'Clone a repository from the internet'.
1. In the dialog which pops up, make **SURE** you are in the URL tab.
1. Paste the URL from the clipboard, and allow Github Desktop to set the correct download directory for you.
   We get:
   ```bash
   C:\Users\DigitalLabs\Documents\GitHub\little_list
   ```
1. Click 'Clone'.
1. GitHub Desktop will download the repo for you.
1. GitHub Desktop will offer to 'Show in Explorer`. Select this option, and bring up an explorer window.
1. In Explorer, select the path from the address bar, and copy it.
1. Bring up a command window. Type the following: `cd `  
   note the space!
1. Now paste the clipboard. We get:
   ```
   cd C:\Users\DigitalLabs\Documents\GitHub\little_list
   ```
   ... hit return to go to the root of your project.
1. Now go to the root of the little_list code. Type:
   ```
   cd .\little_list\code\little_list
   ```
#### Prepare the code
Like all projects in GitHub, little_list has a .gitignore file, which tells the Git client not to check in the binary files of the project, generated as part of the build process. This is a pretty standard file, which we got from [here](https://github.com/ionic-team/ionic/blob/master/.gitignore) use it in your next project.
Because of the .gitignore file, the source code comes to us in a pretty basic state; it needs to be prepared.

#### javascript
The javascript part of our cross-platform application needs a whole load of dependencies, which are stored in the project's package.json file. This is read, and the dependencies installed into `./node_modules`.

1. In the command prompt (at the root of the source code) type:
   ```bash
   npm install
   ```
   ... you'll find the node package manager goes away and gets all the dependencies.
   ... it will attempt to do a native build of some of them, and this is where you WILL need the ntive build tools we installed earlier.

#### Platform

1. Time to add native capability to the project. 
1. At the Command Prompt, type:
   ```bash
   ionic cordova platform add android@6.3.0
   ```
1. This will attempt to generate the underlying project code. 
1. At this point, all should be OK, and the command should complete with a few warnings.
1. The number after the @ is really important! It's the version of the builder framework, used to build the underlying Android project source code.

#### Build

1. Now we're going to go for a build.
1. At the Command Prompt, type:
   ```bash
   ionic cordova build android
   ```
1. The build process should run, and complete:
```
BUILD SUCCESSFUL in 2m 29s
46 actionable tasks: 46 executed
Built the following apk(s):
        C:\Users\DigitalLabs\Documents\GitHub\little_list\little_list\code\little_list\platforms\android\app\build\outputs\apk\debug\app-debug.apk
```

### Deployment
When you have a build, Ionic and Cordova have the tools to deploy to a device. Doing this is preferable to running in emulator.  
Device connection is handled by the native build tools, so in this case it's the Android tool-chain. Google provides USB drivers for windows, and a tool called the ADB (Android Debug Bridge) to make the necessary software connections between your application and a debugger.  
You'll need to activate debug functionality on your device.  
#### Activate your device
Most device manufacturers have buried this functionality in their user interfaces, so it's wise to simply google for what you need to do. Which is:
1. Allow installation of non-Play store apps (side loading)
1. Activate debugging
1. Trust the computer which you are making the connection from
#### Install the Google tools
This is handled by Android Studio:

1. Install the Google USB Drivers:
   1. Start Android Studio
   1. On the main front page, find the gear 'config' button, press it, and choose 'SDK Manager' from the drop-down list.
   1. In the SDK Manager, go to the 'SDK Tools'.
   1. You'll find a big list of components. Find the one called 'Google USB Driver'. Check its select box.
   1. Find the 'Apply' button, to apply this change.
   1. The SDK Manager will download and install the driver.
1. Put the ADB in your PATH
   1. In the SDK Manager, the box at the top is labelled 'Android SDK Location'.
   1. Copy the path in this box to the clipboard
   1. Use the Windows Start Bar's search box to bring up 'Environment Variables' for your account
   1. Find the Environment Variable, PATH.
   1. Add a ';' delimiter to the last entry, and then paste in the path from the clipboard. Add the subdirectory 'platform-tools'. For example
      * C:\some-other\path;C:\Users\DigitalLabs\AppData\Local\Android\Sdk\platform-tools
   1. Bring up a NEW command prompt, and type 
   ```
   adb version
   ```
   You should see something like
   ```
   Android Debug Bridge version 1.0.40
   Version 4986621
   Installed as C:\Users\DigitalLabs\AppData\Local\Android\Sdk\platform-tools\adb.exe
   ```
#### Connect your device
Now you can connect your device via USB. 

1. Windows should recognise you have device connected, and ask what you want to do with this device.
   * Choose 'Take no action'
1. On the device, you may have a notification that you are connected for debugging
   * you may be asked if you trust this computer - confirm this.


#### Confirm the connection

1. in the command prompt, type:
```
adb devices
```
you should get a response like:
```
List of devices attached
04d38ef7003c09c9        device
```

You're ready to deploy to device!

#### Deploy

In the command prompt, type:
```
ionic cordova run android
```
the build process will be run again. If all goes well, the process should complete like this:
```
BUILD SUCCESSFUL in 4s
46 actionable tasks: 1 executed, 45 up-to-date
Built the following apk(s):
        C:\Users\DigitalLabs\Documents\GitHub\little_list\little_list\code\little_list\platforms\android\app\build\outputs\apk\debug\app-debug.apk
ANDROID_HOME=C:\Users\DigitalLabs\AppData\Local\Android\Sdk
JAVA_HOME=C:\java\jdk1.8.0_202
No target specified, deploying to device '04d38ef7003c09c9'.
none
Skipping build...
Built the following apk(s):
        C:\Users\DigitalLabs\Documents\GitHub\little_list\little_list\code\little_list\platforms\android\app\build\outputs\apk\debug\app-debug.apk
Using apk: C:\Users\DigitalLabs\Documents\GitHub\little_list\little_list\code\little_list\platforms\android\app\build\outputs\apk\debug\app-debug.apk
Package name: io.ionic.starter
LAUNCH SUCCESS
```

### Debug
There are lots of ways of debugging applications written with the Cordova toolchain:
1. Use the browser
1. Use Visual Studio Code
1. Use Visual Studio

Debugging with the browser is very convenient, but you need to use Chrome for Android devices, and Safari for iOS devices. The downside is that it doesn't integrate very well with your coding environment. Visual Studio has many tools for helping with Cordova development, but it tends to wrap everything in its own project format.
We've found Visual Studio Code gives us the right combination:

##### Cordova Tools
1. Run a new instance of Visual Studio Code
1. Install the VS Code Extension ['Cordova Tools'](https://marketplace.visualstudio.com/items?itemName=vsmobile.cordova-tools)
1. You'll need to re-load VS Code for the changes to take effect.

##### The editor
1. Use VS Code to open the root directory of the little_list Cordova project 
   * that's the directory which has the `package.json` file
1. Click on the 'Explorer' icon in VSCode's toolbar. You can see:
   * little_list - file tree, nicely colour coded according to file type
1. Use the file tree to open the following file
   * `<root>\www\js\app_specific\events\events.service.js`

##### Outline view
1. In the 'Explorer' pane, you can see
   * 'Outline' - this is a symbolic view of all the items in that file; functions, variables, etc. Useful!
1. Use the Outline view to find the function `createDummyEvents`

##### Breakpoints
1. In the editor pane, you'll find you can click on the left-hand side, to create a break-point in the function `createDummyEvents`

##### Run the App
1. Click on the 'Debug' icon in VS Code's toolbar. 
   * You get the 'Debug' Pane being displayed.
   * You can see a Green 'play' arrow at the top, with a drop-down, next to it. The default is 'Run Android on device'.
   * You can see a 'gear' settings button next to that
   * You can see a button marked 'debug console` next that
1. Press the 'debug console' button, to get a debug window 
1. Press the play button to start a debug session
1. You'll get a build process output appearing, followed by:
```
App successfully launched
Attaching to android
Forwarding debug port
Attaching to app.
```
1. On the device, you'll see your app has launched.
1. On the device, press the 'Update' button, in the little_list app.
1. The app moves into the 'Updating' state.
1. After a few moments, you should see the breakpoint hit in VSCode. 


## Summary

We've gone right through the set-up process for a cross-platform development on Windows 10, using Android as the target.
Along the way, we've seen all the technologies on which this depends, and finally, we've topped it off with a really lightweight, elegant IDE, which we can use to debug cross-platform applications, live, on-device.


 


  


