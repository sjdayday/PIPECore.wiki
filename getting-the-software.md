[back](https://github.com/sjdayday/PIPECore/wiki)

This assumes you are familiar with git, but may not have retrieved a pull request before.  

1. git clone https://github.com/sarahtattersall/PIPECore.git
1. cd PIPECore/.git
1. edit file "config", using your editor of choice
1. Under the section for remote "origin", add this line and save the file:   
<pre>  
  fetch = +refs/pull/\*/head:refs/remotes/origin/pr/\* 
</pre>
1. cd ..
1. git fetch origin      
Among other responses, you should see a line:   
<pre>
  \* \[new ref\]    refs/pull/7/head -> origin/pr/7
</pre>
1. git checkout pr/7
 
The config file, after you edit it, should look something like this:

<pre>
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
        <strong>fetch = +refs/pull/*/head:refs/remotes/origin/pr/*</strong>
[branch "master"]
        remote = origin
        merge = refs/heads/master
</pre>

Once you have checked out pr/7, there will be an additional section:

<pre>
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
<strong>[branch "pr/7"]
        remote = origin
        merge = refs/heads/pr/7</strong>
</pre>
