# Local Installation

***

***
StEWI was developed on Windows 10 using the PyCharm Python IDE, Community Edition.

## Working from the latest code in master branch using PyCharm in Windows

## Prerequisites

1. **Windows** development machine preferred

2. **Git** - [https://git-scm.com/downloads](https://git-scm.com/downloads)
a. Plus any Git clients you wish to use.

3. **Python 3.6.5 or greater** - [https://www.python.org/downloads/](https://www.python.org/downloads/)

4. **JetBrains PyCharm Community Edition** - [https://www.jetbrains.com/pycharm/download/](https://www.jetbrains.com/pycharm/download/)

5. Python packages **pandas**, **requests**, and **numpy**. The [requirements.txt](https://github.com/USEPA/standardizedinventories/blob/master/requirements.txt)
file lists the minimum version that can be used. The latest version of these packages
can be installed with pip from the command line:

```buildoutcfg
>pip install pandas #note this also installs numpy because it is a dependency
>pip install requests
```

## Steps

1. Unless you are part of the project team, [fork](https://guides.github.com/activities/forking/)
 the repository to create your own fork.

1. Open PyCharm. Close all existing projects.

2. Select 'Check out from Version Control'.

3. Copy and paste the git URL from the repository home page for your forked repository into the 'URL' field. It is available
by clicking on 'Clone' on that page and copying the URL. Putting in the URL should auto-populate the 'Directory' field. Click 'Clone'.
![pycharm_startup](images/pycharm_startup.png)

4. Open the project. Then set each of the four module directories (chemicalmatcher,
facilitymatcher, stewi, stewicombo) to 'Sources Root', by right-clicking on each directory and selecting
'Mark Directory As'>'Sources Root'
Once done, each directory should turn blue
![pycharm_startup](images/sources_root.png)
5. Restart Pycharm

6. Once back in, you should be able to open any .py
 file and run code line by line with  
`Shift+Ctrl+E`
