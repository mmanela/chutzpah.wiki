With Chutzpah when your unit tests are not passing or working as expected you have a few different options for debugging them.

## Debugging in Browser
The best and most consistent way to debug JS unit tests is to open them in a browser and use the browser's built in developer tools. There are a few ways to do this with Chutzpah. If you are using the command line executable you can run:

```
chutzpah.console.exe myTest.js /openInBrowser
```

This will launch the test in the default browser. You can also specify the browser you want (either IE, Chrome or Firefox):

```
chutzpah.console.exe myTest.js /openInBrowser firefox
```

If you are using the Chutzpah Context Menu extension you can launch the test in a browser from the right-click menu.

## Debugging with Tracing
Chutzpah is able to generate a detailed trace log to help troubleshoot issues.  Running

```
chutzpah.console.exe myTest.js /trace
```

Generates a chutzpah.log file which will have details about everything chutzpah tried to do.

## Debugging in Visual Studio
If you are using either of the Chutzpah Visual Studio extensions you can also (as of version 4.1.0) debug your JS tests from inside of the IDE. You can set breakpoints in your JS files and launch using the Visual Studio Debugger by clicking:

__Debug Tests__ when using the Chutzpah Test Adapter Plugin

![](https://raw.githubusercontent.com/mmanela/chutzpah/master/doc/images/adapterDebuggerMenu.png)

or

__Run Chutzpah With -> Debugger__ when using the Chutzpah Context Menu Extension 

![](https://raw.githubusercontent.com/mmanela/chutzpah/master/doc/images/contextmenu_debugger.png)


Chutzpah will then launch Internet Explorer and attach the Visual Studio Debugger to it


__NOTE:__ Before this will work you must ensure script debugging is enabled in IE by going  Tools->Internet Options->Advanced and unchecking both __Disable script debugging__ settings.

![](https://raw.githubusercontent.com/mmanela/chutzpah/master/doc/images/IEScriptSettingsForDebugger.png)

