## Official Git Configuration Documentation
[https://git-scm.com](https://git-scm.com/docs/git-config)

## Our Git Configuration
When running Git, it's easier on you to store some things in a `.gitconfig` file.  Most things you might want to store in the global config, but there is the option to have a project-specific config in case you need to override options.

### Location:
* Windows
  * **Global**: `C:\Users\<username>\.gitconfig`
  * **Local**: `./<project folder>/.git/config`
* Unix / MacOS
  * **Global**: `~/.gitconfig`
  * **Local**: `./<project folder>/.git/config`

Let's make sure our basic git credentials are listed to save time later.  Place these settings wherever fits your case.  For instance, you can place `user` section in the local config and leave the `alias` section on its own in the global config.

```
[user]
    name = <your name>
    email = <your github email>
```

Now we can add some aliases to your profile to make our life a little easier.  Feel free to add more to your own profile and make suggestions to this article.

```
[alias]
    s = status
    co = checkout
    br = branch
    # log ;
    lg = log --oneline --graph --decorate --prety=format: %Cgreen(%cr)
    l = log -C --decorate
    ls = log -C --stat --decorate
    lsp = log -C --stat -p --decorate
    lg = log --graph '--pretty=tformat:%Cblue%h%Creset %Cgreen%ar%Creset %Cblue%d%Creset %s'
    lga = log --graph '--pretty=tformat:%Cblue%h%Creset %Cgreen%ar%Creset %Cblue%d%Creset %s' --all
    l19 = log --graph '--pretty=tformat:%Cblue%h%Creset %Cgreen%ar%Creset %Cblue%d%Creset %s' --all -19
    lsd = log --graph '--pretty=tformat:%Cblue%h%Creset %Cgreen%ar%Creset %Cblue%d%Creset %s' --all --simplify-by-decoration
    # pr
    # pulls specific PR from <SOURCE> and creates a new local branch for testing
    # ex: git pr origin 331
    pr = "!f() { git fetch $1 pull/$2/head:PR-$2; git checkout PR-$2; }; f"
    # sync ;
    # syncs forked repo with upstream/master
    sync = "!f() { : sync ; \
                trap 'echo ERROR: Sync Operation failed; return' ERR; \
                if [[ $1 != \"\" ]]; then \
                    echo Checking out master branch...; \
                    git fetch origin && git checkout master; \
                    if [ $1 == \"reset\" ]; then \
                        echo Resetting...; \
                        git reset --hard origin/master; \
                    elif [ $1 == \"rebase\" ]; then \
                        echo Rebasing...; \
                        git rebase origin/master; \
                    else \
                        echo Invalid Sync option; \
                        exit 1; \
                    fi; \
		    git push origin master --force; \
                else \
                    echo No Sync option found. Use either *reset* or *rebase* to sync your fork; \
                    exit 1; \
                fi; \
            }; f"
    # NEW review ;
    # pushes pr to origin
    # ex: git review PR-1234
    review = "!f() { git push -u origin $1; }; f"
```

## Full File
`~/.gitconfig`
```
[user]
    name = <your name>
    email = <your github email>

[alias]
    s = status
    co = checkout
    br = branch
    # log ;
    lg = log --oneline --graph --decorate --prety=format: %Cgreen(%cr)
    l = log -C --decorate
    ls = log -C --stat --decorate
    lsp = log -C --stat -p --decorate
    lg = log --graph '--pretty=tformat:%Cblue%h%Creset %Cgreen%ar%Creset %Cblue%d%Creset %s'
    lga = log --graph '--pretty=tformat:%Cblue%h%Creset %Cgreen%ar%Creset %Cblue%d%Creset %s' --all
    l19 = log --graph '--pretty=tformat:%Cblue%h%Creset %Cgreen%ar%Creset %Cblue%d%Creset %s' --all -19
    lsd = log --graph '--pretty=tformat:%Cblue%h%Creset %Cgreen%ar%Creset %Cblue%d%Creset %s' --all --simplify-by-decoration
    # pr
    # pulls specific PR from <SOURCE> and creates a new local branch for testing
    # ex: git pr origin 331
    pr = "!f() { git fetch $1 pull/$2/head:PR-$2; git checkout PR-$2; }; f"
    # sync ;
    # syncs forked repo with upstream/master
    sync = "!f() { : sync ; \
                trap 'echo ERROR: Sync Operation failed; return' ERR; \
                if [[ $1 != \"\" ]]; then \
                    echo Checking out master branch...; \
                    git fetch origin && git checkout master; \
                    if [ $1 == \"reset\" ]; then \
                        echo Resetting...; \
                        git reset --hard origin/master; \
                    elif [ $1 == \"rebase\" ]; then \
                        echo Rebasing...; \
                        git rebase origin/master; \
                    else \
                        echo Invalid Sync option; \
                        exit 1; \
                    fi; \
		    git push origin master --force; \
                else \
                    echo No Sync option found. Use either *reset* or *rebase* to sync your fork; \
                    exit 1; \
                fi; \
            }; f"
    # NEW review ;
    # pushes pr to origin
    # ex: git review PR-1234
    review = "!f() { git push -u origin $1; }; f"
```