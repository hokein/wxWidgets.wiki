This guide will get you up and running with your own git-svn clone of the wxWidgets Subversion repository in about 3 minutes flat instead of the typical 20 hours it takes to clone on your own.

````bash
git svn init https://svn.wxwidgets.org/svn/wx -T wxWidgets/trunk -b wxWidgets/branches -t wxWidgets/tags
git config svn.authorsfile authors.txt
````