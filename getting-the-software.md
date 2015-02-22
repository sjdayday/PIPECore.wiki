This assumes you are familiar with git, but may not have retrieved a pull request before.  

1. git clone https://github.com/sarahtattersall/PIPECore.git
1. cd PIPECore/.git
1. edit file "config", using your editor of choice
1. Under the section for remote "origin", add this line and save the file:   fetch = +refs/pull/*/head:refs/remotes/origin/pr/*
1. cd ..
1. git fetch origin  (among other responses, you should see a line:   "* [new ref]    refs/pull/7/head -> origin/pr/7)"
1. git checkout pr/7
 





[core]
        repositoryformatversion = 0
        filemode = true
        bare = false
        logallrefupdates = true
        ignorecase = true
        precomposeunicode = true
[remote "origin"]
        url = https://github.com/sarahtattersall/PIPECore.git
        fetch = +refs/heads/*:refs/remotes/origin/*
        fetch = +refs/pull/*/head:refs/remotes/origin/pr/*
[branch "master"]
        remote = origin
        merge = refs/heads/master

and here's what it looks like after the pr/7 checkout: 

[core]
        repositoryformatversion = 0
        filemode = true
        bare = false
        logallrefupdates = true
        ignorecase = true
        precomposeunicode = true
[remote "origin"]
        url = https://github.com/sarahtattersall/PIPECore.git
        fetch = +refs/heads/*:refs/remotes/origin/*
        fetch = +refs/pull/*/head:refs/remotes/origin/pr/*
[branch "master"]
        remote = origin
        merge = refs/heads/master
[branch "pr/7"]
        remote = origin
        merge = refs/heads/pr/7

Steve


On Thu, Feb 19, 2015 at 12:02 PM, Sean Trott <trott.sean@gmail.com> wrote:

    Sure, so I actually just started a different directory: /Users/seantrott/icsi/petri, instead of /Users/seantrott/icsi/xnet. From there:

    $ git clone https://github.com/sarahtattersall/PIPECore.git
    (Successful)
    $ cd .git
    $ vi config
    (Edited config file, changed "fetch" line to:
    fetch = +refs/pull/*/head:refs/remotes/origin/pr/*)
    $ cd..
    $ git fetch origin
    (Successful:  received objects:

     * branch            master     -> FETCH_HEAD

     * [new ref]         refs/pull/6/head -> origin/pr/6

     * [new ref]         refs/pull/7/head -> origin/pr/7)

    $ git checkout pr/7