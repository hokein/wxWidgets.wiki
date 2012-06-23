The following describes how to set up a clone of this wxWidgets git repository so that it can still be used together with `git-svn` for direct interaction with the upstream SVN repository. This is mostly of interest to committers, who get the benefit of being able to pull from each other. Normally, each `git-svn` clone of a SVN repository has different commit hashes despite having the same `git-svn-id`; this way, they'll be the same and correspond to this repositories' hashes.

These instructions are based on [the very useful Chromium git notes](http://code.google.com/p/chromium/wiki/GitCookbook#Making_your_git_svn_{fetch,rebase}_go_fast). They key is to set up your clone so that the `origin` remote and `git-svn` update into the same place. We'll use `origin/master` as this place for simplicity, but it doesn't really matter.

## Setup

First, make a git clone:
    git clone git://github.com/wxWidgets/wxWidgets.git

Now add git-svn configuration to it. Add this section to the `.git/config` file:

    [svn-remote "svn"]
        url = https://svn.wxwidgets.org/svn/wx
        fetch = wxWidgets/trunk:refs/remotes/origin/master
        #branches = wxWidgets/branches/*:refs/remotes/*
        #tags = wxWidgets/tags/*:refs/remotes/tags/*

Notice that it doesn't use the usual `refs/remotes/trunk` that git-svn normally uses. Instead, it points to `origin/master`, *the same as the "origin" remote*. The other change we made was that we commented out branches and tags -- if you leave them in, git-svn will still fetch non-trunk branches and tags directly from SVN.

Finally, run `git svn info` to force git-svn synchronization; this will be very fast and will produce output similar to this:

    $ git svn info
    Migrating from a git-svn v1 layout...
    Data from a previous version of git-svn exists, but
    	.git/svn
    	(required for this version (1.7.7) of git-svn) does not exist.
    Done migrating from a git-svn v1 layout
    Rebuilding .git/svn/refs/remotes/origin/master/.rev_map.c3d73ce0-8a6f-49c7-b76d-6d57e0e08775 ...
    r1 = 1b66e7e5ab419c5f91fc799c50addc42ef36e23b
    r2 = 67341c96986877e4458874430d8108e40d63294c
    r9 = 5202bbb5deb102a3f49ddd9cf3c83ccdfb708bd4
    r10 = 4397dddc36e43f73467a7c1c7966897b010c78bd
    ...
    r69324 = 1dfb4cad9180ebed0a8489357e3b5725cca76ef6
    Done rebuilding .git/svn/refs/remotes/origin/master/.rev_map.c3d73ce0-8a6f-49c7-b76d-6d57e0e08775
    Path: .
    URL: https://svn.wxwidgets.org/svn/wx/wxWidgets/trunk
    Repository Root: https://svn.wxwidgets.org/svn/wx
    Repository UUID: c3d73ce0-8a6f-49c7-b76d-6d57e0e08775
    Revision: 69324
    Node Kind: directory
    Schedule: normal
    Last Changed Author: Steve Lamerton
    Last Changed Rev: 69324
    Last Changed Date: 2011-10-07 23:25:59 +0200 (Fri, 07 Oct 2011)
    $

## Updating

To update your repository, just run `git fetch`, followed by `git svn rebase`. Any operation that triggers `git svn fetch` will run much faster after `git fetch`, as it will only match existing commits to their SVN counterparts, instead of talking to the SVN server directly. Example output:

    $ git fetch
    remote: Counting objects: 17, done.
    remote: Compressing objects: 100% (3/3), done.
    remote: Total 10 (delta 8), reused 9 (delta 7)
    Unpacking objects: 100% (10/10), done.
    From git://github.com/wxWidgets/wxWidgets
       48efa69..1dfb4ca  master     -> origin/master
    $ git svn rebase
    Partial-rebuilding .git/svn/refs/remotes/origin/master/.rev_map.c3d73ce0-8a6f-49c7-b76d-6d57e0e08775 ...
    Currently at 69322 = 48efa697d451aa9ba6348c52cc4bd6d86bb9c96c
    r69323 = 3c58557237c292a3d8f2588e45469e1bb9de7552
    r69324 = 1dfb4cad9180ebed0a8489357e3b5725cca76ef6
    Done rebuilding .git/svn/refs/remotes/origin/master/.rev_map.c3d73ce0-8a6f-49c7-b76d-6d57e0e08775
    First, rewinding head to replay your work on top of it...
    Fast-forwarded master to refs/remotes/origin/trunk.
    $

A simple way to ensure this is to get into the habit of using aliases that do the right thing. Define them as follows:

    $ git config alias.spull '!git fetch && git svn rebase --local'
    $ git config alias.spush '!git fetch && git svn dcommit'

You can now use them to safely update and commit your tree: git spull to get the latest changes, git spush to commit your local revisions.