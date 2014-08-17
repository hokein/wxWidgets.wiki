
##Week1

### Process
- Integrated wxWebviewChromium on windows. Right now we can build it to static library, and webview_chromium sample runs normally.
- Started porting wvc to linux platform, I have set up a dev environment, built wxWidgets successfully. I have filed some dev-steps, see here.

## Plan of next week
- There are some issues when building wvc as dynamic library(dll), I will fix it first.
- Try to investigate and port wvc on linux platform to see whether there are some gap issues.

##Week2

###Process
- Finished dynamic build on windows.
- Fixed some issues about build configuration(Thanks for Steven@ and Vadim@'s help!).
- Have started to port on Linux platform:

I tried to add webview_chromium source code to wxwebview library, and found some differences about CEF3 on window and Linux. I have figured out how to use CEF3 in our own custom application, created a simple usage sample on linux, for more details please refer to: https://github.com/hokein/cef3simple.

Right now I can build wxwebview library successfully on Linux. But it will need more efforts about it.

### Plan of next week

- Continue to port to Linux platform

I will make sense to build webview_chromium sample.

## Week3

### Process

- Solved bakefile_gen doesn't generate samples/webview_chromium on Linux

We should need to add the sample to configure.in files. https://github.com/hokein/wxWidgets/blob/SOC2014_WEBVIEW_CHROMIUM/docs/tech/tn0001.txt is a useful material.

- Success port to Linux platform

I have integrated CEF messageloop into wxwidget messageloop through idle event, this way works well on both windows and Linux platform.
Now webview_chromium sample can runs and most of function can works(See the below screenshot). But there are still one thing, I still can not figure out a way to host the browser window to wxwidget window.


### Plan of next week

- Continue to host the browser window to wxwidget window.


## Week4

### Process

This week, I spent most of time on hosting CEF browser window to wxWidgets windows.

- Success to host CEF browser window to wxWigets window.

Right now, wxWebviewChromium on Linux platform are almost finished. The sample works fine.
Thanks for Vadim@, Steven@ and Stefano@‘s help.

### Plan of next week 

- Start mac OS X porting.


## Week5

### Process

This week, I started working on mac OS X porting. 

- Setup mac OS X dev environment

Success to compile wxWidgets(xcode building) and build CEF on OS X. 

- Fix a warning issue on linux. 

Thanks for Steven@'s pointing out.

### Plan of next week

- Go on mac OS X porting

I plan to build wxWebviewChromium on xcode first. I know wx provides xcode build file (build/osx/wxcocoa.xcodeproj & samples/minimal/minimal_cocoa.xcodeproj).


## Week 6 

### Process

- Passed SoC midterm evaluation. Thanks for all guys, especially Steven@.
- Finished mac OS X porting

wxWebviewChromium can be able to build with static/dynamic library in xcode(based on the src/build/wxcocoa.xcodeprj project file), supported cocoa.
Most webview features are supported now.
Now on OS X platform, wxWebviewChromium is using the newest release version CEF3.1750.1738, the other platforms(window and linux) are using CEF3.1650.1562.


### Plan of next week

- Add support for CEF3.1750.1738 on Windows/Linux system.
- Support custom handler

Now wxWebviewChromium doesn't support any custom handler. I plan to spend some time on investigating how to implement this in CEF.  

### Question

- Do we need to support makefile on OS X platform?

The bakefile system doesn't generate xcode project file. I'm not an expert on bakefile/makefile.

As far as I know, application (App bundle) layout on OS X is quite different with other two platforms. From[1], the application layout on Mac OS X is not very flexible.
We need to do more work manually(Running several scripts) when using CEF in our own application, such as create another helper app, redirect executable path and so on.

Providing xcode build project is a more simple and easy way to build wxWebviewChromium on OS X.


## Week 7

### Process

- Upgrade to the newest CEF release version 3.1750.1738
Have test on Win/Linux/OS X three platforms and works fine.

- Add custom handler supports
webviewChromium now supports custom handler(wxFileSystem and wxMemoryFSHandler).

- Add visual studio 2010 building project supports.
Bakefile system only generate up to VS2008 project file, I add VS2010 project support, end developer can build webviewChromium directly in VS2010.

- Update building document and tutorial.


### Plan of next week

- Investigate on how to build wxwebviewChromium with makefile on OS X.

- Check webviewChromium on Linux Unity desktop.

On linux platform, webviewChromium works as expected on XFCE desktop.
I remember Steven@ met an issue when testing it on Unity desktop. I plan to setup an environment and to check it.

## Week 8

### Process

- Test webviewChromium on Ubuntu12.04 Unity&Gnome desktop environment.
I installed a new ubuntu12.04 VM and have test it, the sample works fine.

- Investigated building webviewChromium with makefile on OS X.
I have done some investigation about this, I believe it's possible to do this through makefile and bakefile system.
Besides, I have written a Makefile about building the CEF simple sample(see [1](https://github.com/hokein/cef3simple/blob/master/mac/src/Makefile)), and succeed to build the sample!

- Fixed the close crash issue on OS X
On OS X, it will crash when closing the webview sample, while on Windows/Linux platforms the crash doesn't appear. I have spend more than two day on fixing this, unfortunately, I couldn't figure out the reason. Besides, I have posted this issue to CEF community[2](http://www.magpcss.org/ceforum/viewtopic.php?f=6&t=11922&sid=97db57f60cc3870c21dd2a7cbb4b7dae
), but there are still no reply yet.

Currently, I use a hacking way to fix this(Calling CEFShutdown on WebFrame::OnClose only On OS X). Everything works fine on three platforms. 

###Plan of next week

- Continue on working makefile building on OS X.
- I'd suggest to add a `--enable-webview-chromium` flag in wxwidgets building configure to turn on/off the webviewChromium


##Week 9

###Process

- Add makefile build supports on OS X.
Now on OS X, you can build webview_chromium through xcode or makefile!
- Add a `--enable-webviewchromium` configure flag to enable this feature.

### Plan of next week

- Recheck whether the makefile building is still available on Linux.
- Keep on working on adding `--enable-webviwchromium` configure flag.

#Question

Now I follow the [doc](https://github.com/wxWidgets/wxWidgets/blob/master/docs/contributing/how-to-add-new-wxUSE_XXX.md
) to add the `--enable-webviewchromium` flag to enable webview chromium feature, but have a confusions:
I have added a `wx_WEBVIEW_CHROMIUM` macro and set 1 by default in "include/wx/setup_inc.h", I wonder there is a way to reset  the `wx_WEBVIEW_CHROMIUM` macro in the code.
If I want to set the `wx_WEBVIEW_CHROMIUM` as 0 by default in "include/wx/setup_inc.h", and reset it to 1 by running "./configure --enable-webviewchromium".

Is there a way to do this? Thanks!


##Week 10

### Process

- Finished adding `enable-webviewchromium` configure options and works as expected(Thanks for Steven@ and Valim@'s suggestions)
- Test it on Linux platform.
- Update the document.

### Plan of next week

- Create a new library webview_chromium instead of integrating chromium related code to current wxwebview library.
- Move cef directory to src/ directory for better structure.
- Prepare to rebase the upstream master branch.


## Week 11

### Process

- Removed the cef related code from webview library and created a new independent webviewchromium library.

Now webviewChromium will not break wxWidgets building if developer doesn't have cef in src local directory.
We only support WebviewChromium feature when developer explicitly specify it(through `--enable-webviewchromium` option in configure command).

- Added VS2010&VS2012&VS2013 webviewchromium library project files.
- Moved the default cef folder from wx_root/cef to wx_root/src/cef.
- Fixed webview library mingw building error on windows.
- Add webviewChromium OS X app bundle structure explaination.

### Plan of next week

- Rebase to master branch.

## Week 12

### Process

- Rebased to master branch.
- Updated the document, see [here](https://github.com/hokein/wxWidgets/blob/SOC2014_WEBVIEW_CHROMIUM/interface/wx/webview_chromium.h)
- Add link path during compiling, now there is no need to specify libcef.so path to LD_LIBRARY_PATH on Linux.

