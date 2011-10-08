This guide will get you up and running with your own git-svn clone of the wxWidgets Subversion repository in about 3 minutes flat instead of the typical 20 hours it takes to clone on your own.

A copy of the authors.txt file mentioned below can be downloaded from here:
https://github.com/downloads/wxWidgets/wxWidgets/authors.txt

````bash
# Clone locally - make sure the refs/remotes/ space matches the server
mkdir wxWidgets
cd wxWidgets
git init
git remote add origin git@github.com:wxWidgets/wxWidgets.git
git config --replace-all remote.origin.fetch '+refs/remotes/*:refs/remotes/*'
git fetch

# Prevent fetch/pull from remote git server in the future, we only want to use git svn for future updates
git config --remove-section remote.origin

# Create a local branch from one of the branches just fetched (create other branches in the same way)
git checkout -b master trunk

# Initialize 'git svn' locally (the URL and -T/-b/-t options should not be changed here)
git svn init https://svn.wxwidgets.org/svn/wx -T wxWidgets/trunk -b wxWidgets/branches -t wxWidgets/tags

# Configure the authors.txt file for matching commit users in all future commits retrieved with 'git svn rebase'.
# You will likely want to stick the authors.txt file somewhere other than inside the repo here.
git config svn.authorsfile authors.txt

# Pull the latest changes from Subversion (won't be needed right away)
git svn rebase
````

Alternatively, if your interest is in using this git repository together with direct access to SVN, follow the instructions from [[Using with SVN]].