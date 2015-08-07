## Assumption
The assumption is you want to be able to run tests on your laptop. While you'll be able to do something with just 4GB dram, typically you'll want 16GB to run big RF tests. Since we chunk data at 1Mbyte boundaries, chunk boundaries are interesting, and we tend to run with larger datasets, and some bugs only show up with larger datasets.

That said, you can also just run h2o.jars on any target machines. Usually linux, but windows targets can be made to work too (if they have ssh, say through cygwin)


Many people just copy jars to other machines, and start a H2O cloud, and then use the browser to do testing. This assumes you want to do junit and python testing. (no details on writing junit tests.

If you're running windows, the stuff below assumes you will run Windows Python (in a Cmd.exe). If you want to run within Cygwin, there's another page covering the Python install: https://github.com/0xdata/h2o/wiki/Installing-Python-inside-Cygwin

## Notes on what's missing lately..(this should be at the bottom)

Keep some notes here on what failed on my new machine build after I "thought" I did everything

gradle build:

    :h2o-py:buildDistTraceback (most recent call last):
      File "setup.py", line 5, in <module>
        import h2o
      File "/home4/jenkins/jobs/rpeck_runit_small/workspace/h2o-py/h2o/__init__.py", line 407, in <module>
        from h2o import *
      File "/home4/jenkins/jobs/rpeck_runit_small/workspace/h2o-py/h2o/h2o.py", line 13, in <module>
        import tabulate
    ImportError: No module named tabulate
     FAILED

need to 

    pip install tabulate

### make sure pip and setuptools are up to date when installing most anything nowadays! (wheel!)

    sudo apt-get install python-pip
    pip install pip --upgrade --force-reinstall

then go to a new shell (path changes for pip)

    bash
    # setuptools. This should update distribute too or no?
    wget https://bootstrap.pypa.io/ez_setup.py -O - | sudo python 
    pip install setuptools --upgrade --force-reinstall
    # if you don't the above and in this order, you sometimes get stuck with distribute 0.6.24dev-r0
    pip install distribute --upgrade

    pip list | egrep '(distribute|setuptools|pip)'

    distribute (0.7.3)
    pip (7.0.3)
    setuptools (17.0)


Then you can install wheel. (reinstall to be sure

    pip install wheel --upgrade --force-reinstall

### ndg-httpsclient

This stuff showed up while upgrading all python packages..more a system maintenance issue.

Python starts to complain about InsecurePlatformWarning with latest installs.  


    Successfully uninstalled matplotlib-1.4.0
    Successfully installed matplotlib-1.4.3 nose-1.3.7
    /usr/local/lib/python2.7/dist-packages/pip/_vendor/requests/packages/urllib3/util/ssl_.py:90:    
    InsecurePlatformWarning: A true SSLContext object is not available. This prevents urllib3 from 
    configuring SSL appropriately and may cause certain SSL connections to fail. For more information, see 
    https://urllib3.readthedocs.org/en/latest/security.html#insecureplatformwarning.
 

someone says" "Oooops! I had convinced myself that pyOpenSSL was installed, but it wasn't.
If I install ndg-httpsclient along with requests I no longer see the warnings."
 
https://github.com/cedadev/ndg_httpsclient/

A HTTPS client implementation for httplib and urllib2 based on PyOpenSSL. PyOpenSSL provides a more fully featured SSL implementation over the default provided with Python and importantly enables full verification of the SSL peer.

This has been developed and tested for Python 2.6 and 2.7 with pyOpenSSL 0.13 and 0.14.
Version 0.4.0 tested with pyOpenSSL 0.15.1 and Python 2.7 and 3.4. Note that proxy support is only available from Python 2.6.2 onwards. pyasn1 is required for correct SSL verification with subjectAltNames.

    pip install ndg-httpsclient.py", line 1058, in run_setup
      raise DistutilsError("Setup script exited with %s" % (v.args[0],))

 
    ----------------------------------------
    Failed building wheel for cryptography
    Running setup.py bdist_wheel for pyasn1
    Stored in directory: /root/.cache/pip/wheels/31/fb/ce/b94769f0481f94180f1e92307e22b9bf8b9be418ff2e21a36b
 
http://stackoverflow.com/questions/22073516/failed-to-install-python-cryptography-package-with-pip-and-setup-py

For Debian and Ubuntu, the following command will ensure that the required dependencies are installed:

    sudo apt-get install build-essential libssl-dev libffi-dev python-dev -y
 

You should now be able to build and install cryptography with the usual.

    pip install cryptography --upgrade

then

    pip install ndg-httpsclient --upgrade


#### swig/M2Crypto

These are left over on older machines. Not sure if we end up using. Fails pip install --upgrade
seems it needs this. Only do if you see the M2Crypto errors?

    apt-get install swig -y

first, then

    pip install M2Crypto --upgrade

Might be a side-effect of starting to use available wheel installs, now that wheel is available.
rpy/rpy2 seems to not want to upgrade, but that's okay..don't use it 
pycups and psymbc (what's the package name?) too, but don't care.


    smbc/smbcmodule.h:27:26: fatal error: libsmbclient.h: No such file or directory

pycups complains about

    cupsmodule.c:23:23: fatal error: cups/cups.h: No such file or directory

maybe need this first before the /root/pip_upgrade_all.py. Only do these if you see the above errors

    apt-get install libsmbclient-dev -y
    apt-get install libcups2-dev -y

some machines have problems with libxml 

    sudo apt-get install libxml2-dev libxslt-dev python-dev lib32z1-dev -y

pip_upgrade_all.py does:

    #!/usr/bin/python
    # http://stackoverflow.com/questions/2720014/upgrading-all-packages-with-pip
    import pip
    from subprocess import call

    for dist in pip.get_installed_distributions():
        call("pip install --upgrade " + dist.project_name, shell=True)

### Repeat of some R stuff, since noticed some packages weren't installed right

Current R packages we use can be copied from /usr/local/lib/R/site-library on another machine. Maybe need to install.packages("LibLineaR") in R

If rgl didn't install because of GL/gl.h in ubuntu, do this install first

    sudo apt-get install r-base-dev xorg-dev libglu1-mesa-dev mesa-common-dev
    sudo apt-get build-dep r-cran-rgl

probably need to add universe and multiverse repos first /etc/apt/sources.list

    deb http://us.archive.ubuntu.com/ubuntu/ precise universe
    deb-src http://us.archive.ubuntu.com/ubuntu/ precise universe
    deb http://us.archive.ubuntu.com/ubuntu/ precise-updates universe
    deb-src http://us.archive.ubuntu.com/ubuntu/ precise-updates universe

    apt-get update
    # yeah, it finds it after the sources.list is updated
    apt-get install r-cran-rgl

    # seems like these links are the only way to get the .so.3 that some R packages need
    # if they exist already, these won't wipe them out..just say already existing.
    sudo ln -s /usr/lib/liblapack.so.3gf /usr/lib/liblapack.so.3
    sudo ln -s /usr/lib/libblas.so.3gf /usr/lib/libblas.so.3

Then go into R and just do install.packages("rgl") and see that it completes without error
other interesting packages to library("")
quadprog relations expm foreach codetools kernlab

#### phantomjs 2.0.0

best to build it from source to get latest
 
http://phantomjs.org/build.html

First, install the development packages of the following tools and libraries: GNU C++ compiler, bison, flex, gperf, Perl, Ruby, SQLite, FreeType, FontConfig, OpenSSL, and ICU. The actual package names may vary from one distribution to another.

On Debian-based distro (tested on Ubuntu 14.04), run:

    sudo apt-get install build-essential g++ flex bison gperf ruby perl \
      libsqlite3-dev libfontconfig1-dev libicu-dev libfreetype6 libssl-dev \
      libpng-dev libjpeg-dev python

    mkdir ~/phantomjs_dir
    cd ~/phantomjs_dir
    export PHANTOM_JS="phantomjs-2.0.0-linux-x86_64"

    # this is a binary?
    wget https://bitbucket.org/ariya/phantomjs/downloads/$PHANTOM_JS.tar.bz2
    sudo tar xvjf $PHANTOM_JS.tar.bz

    sudo mv $PHANTOM_JS /usr/local/share
    sudo ln -sf /usr/local/share/$PHANTOM_JS/bin/phantomjs /usr/local/bin

    **********************************************************

    # better to get the source
    wget https://bitbucket.org/ariya/phantomjs/downloads/phantomjs-2.0.0-source.zip
    unzip phantomjs-2.0.0-source.zip
    cd phantomjs-2.0.0

    ./build.sh
    # does this work?
    make install
    sudo cp -p bin/phantomjs /usr/local/bin
 
    ***********************************************************

    phantomjs --version

### Setup git
typically you'll want to put the ssh key of your machine in the git profile.

Install git from here:
    https://help.github.com/articles/set-up-git

If you don't want to always type in passwords when pulling from git:
    https://help.github.com/articles/generating-ssh-keys

This will create 'h2o' dir (legacy: was hexbase?)

    git clone git@github.com:0xdata/h2o.git

or thru http

    git clone https://github.com/0xdata/h2o.git



### Install Java
you want 64-bit jdk. jre may not be enough.

All the 0xdata centos machines and ubuntu machines have the latest release of Oracle 1.7

Apparently we want to be able to work with Oracle 1.6 and 1.7 and openjdk1.6. 
Take your pick on what you want to have on your own machine

If you have Ubuntu 12.04, I found it easiest to use a ppa 
per http://www.webupd8.org/2012/01/install-oracle-java-jdk-7-in-ubuntu-via.html

    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt-get install oracle-java7-installer
 

on an LXC ubuntu install, you may need to do this to get the add-apt-repository command

    sudo apt-get install python-software-properties

Installing java on windows: this url may help
http://www3.ntu.edu.sg/home/ehchua/programming/howto/JDK_Howto.html#zz-1.

Although you may just want to follow the Oracle Java 1.6 install directions (for windows or linux or mac).
Links are at 
https://github.com/0xdata/h2o/wiki/Oracle-Java-install-links

Here's a good page that shows how to do it manually (from the oracle rpms) on ubuntu 12.04

    http://askubuntu.com/questions/56104/how-can-i-install-sun-oracles-proprietary-java-6-7-jre-or-jdk

### Install javascript using nvm (don't do this. Use the nodejs install down below)

This is done per-user (say for jenkins and yourself). Not root/sudo

from https://www.digitalocean.com/community/tutorials/how-to-install-node-js-with-nvm-node-version-manager-on-a-vps

    curl https://raw.githubusercontent.com/creationix/nvm/v0.11.1/install.sh | bash

If you have an existing .nvm directory, you might want to delete it.

it probably has these dependencies, but they are already on our ubuntu machines.

    sudo apt-get install build-essential libssl-dev curl git-core

To activate nvm, you need to source it from your bash shell. the install above should have added these lines to your .profile  (.bashrc?) and chmod'ed nvm.sh


    export NVM_DIR="/home/kevin/.nvm"
    [ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh"  # This loads nvm
 
check your .bashrc for this. It might be in your .profile. If so, cut it out into your .bashrc
Or you may have been prompted to add yourself. 

I seem to have a problem with .profile not being used when I "bash"..

UPDATE: on some machines .bashrc isn't used when I su - kevin. So I ended up putting the lines in both .bashrc and .profile on those machines. Putting it in either wasn't sufficient, for the two test cases: 

    bash
    nvm --version

or 

    su - kevin
  

Not exactly sure about the details. On some machines, .bashrc is sufficient.

(jenkins should use $HOME for the home dir because it's home dir may not be the same on all machines (/var/lib vs /home4). This allows the .bashrc to be copied to all jenkins home dirs.

Get the changes to shell

    bash # best to do this for test rather than sourcing something
    nvm --version

Also try what happens when you do this (to make sure you have the .profile vs .bashrc sorted out)

    su - $USER
    nvm --version

See all the versions

    nvm ls-remote

Install 0.11.14 (latest currently)

    nvm install 0.11.14

    nvm alias default 0.11.14
    nvm use default
    node --version

double check it's getting it from your local dir like we expect

    $ which node
    /home/kevin/.nvm/v0.11.14/bin/node

This should have installed npm also

    npm --version

 
#####Troubleshooting

When you don't have all dependencies installed you can not compile/install node.js. Then you will need to clean up ~/.nvm

    rm -rf ~/.nvm/

### Installing bower. No longer needed 

Bower manages javascript dependencies?

    npm install bower -g

It takes a minute with a spinning "\" ..just wait.

check 

    bower --version

### alternative for nodejs install/upgrade for ubuntu. (global install for machine)

Maybe this ppa is best for ubuntu for installing nodejs and keeping it up to date with apt-get upgrade. I did this (not sure how my local/bin copy got affected)

    # current release
    sudo add-apt-repository ppa:chris-lea/node.js 
    sudo apt-get update
    sudo apt-get -y install nodejs

    # development release..shouldn't need this ..if so, don't do the above
    sudo add-apt-repository ppa:chris-lea/node.js-devel
    sudo apt-get update
    sudo apt-get -y install nodejs-devel
    ln -s /usr/bin/nodejs /usr/bin/node


Check npm version afterwards. ls /usr/bin/node should exist. /usr/local/bin/node shouldn't.
same with /usr/bin/npm

     $ ls /usr/local/bin/node
     ls: cannot access /usr/local/bin/node: No such file or directory
     $ ls /usr/bin/node
     /usr/bin/node
     $ ls /usr/bin/node
     /usr/bin/node
     $ ls /usr/local/bin/npm
     ls: cannot access /usr/local/bin/npm: No such file or directory
     $ ls /usr/bin/npm
     /usr/bin/npm

Warning: if you have a /usr/sbin/node it's probably from another package. You should apt-get remove node first, if so.

### Install  a 64-bit python 2.7 (**don't** on Centos: see separate wiki page)

This is only needed on machines that initiate tests. If you're doing multi-machine testing, you don't need python on all the target machines. (No python is executed on target machines in a cloud).

I don't think we need 64-bit python it's good to be aligned to everything else.

We use some features in unittest that are not available in python 2.6
so you need python 2.7.

#### on ubuntu

    sudo apt-get install python-setuptools python-dev build-essential

#### on Mac
mac os x may already have python 2.7. Snow Leopard may only be python 2.6.
I've not done python on a Mac, but here's a recent page that seems to cover the bases:

    http://wolfpaulus.com/journal/mac/installing_python_osx
    mac os x comes with python 2.7 already installed?

#### on Windows 

    Check if your os is 32-bit or 64-bit. Windows 7 has this in control panel, system ...

    get the right one (python 2.7.3 and 32 or 64-bit) from http://www.python.org/getit/
    ie.  
    http://www.python.org/ftp/python/2.7.3/python-2.7.3.amd64.msi or 
    http://www.python.org/ftp/python/2.7.3/python-2.7.3.msi

##### Using Windows machines as targets, don't need python install at all
You don't need python or paramiko on the target machines. Only the source machine (the one you do 'python test*py' on). The other machines I guess need to support ssh and ftp. but you must be running cygwin on those? Windows doesn't have ssh naturally, although openssh can be installed on windows. cygwin might be easiest, but there's also  http://sshwindows.sourceforge.net/ or other ssh servers for windows that might work.

#### Centos details
Centos requires Python 2.6 as default. There are instructions on another h2o wiki page ( https://github.com/0xdata/h2o/wiki/Installing-python-2.7-on-centos-6.3.-Follow-this-sequence-exactly-for-centos-machine-only ) if you need to install both 2.7 and 2.6 on a centos machine. 

Python 2.7 is already installed on the 0xdata centos machines, and should be the default if you execute "python" at the command line. Python 2.6 is still on those machines, with a path that yum apparently is satisfied with.


### Install easy_install
Install Setup Tools (this includes easy_install)

#### Unix-based Systems including Mac OS X
Here's an easy way:

Download ez_setup.py and run it using the target Python version. The script will download the appropriate version and install it for you:

    wget https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py -O - | python

Note that you will may need to invoke the command with superuser privileges to install to the system Python.

#### General case

Seems like they have newer/easier instructions at https://pypi.python.org/pypi/setuptools/0.9.8 for various OSes. Go there.  Looks like they say ez_setup.py can do windows setup cleanly now?


####Windows issues with path and finding python and easy_install from the cmd prompt.
You may need to add the path to the install dir (C:\Python27) to PATH, if typing 'python" at the cmd commandline results in 'python not found'. 

Windows has a built-in dialog for changing environment variables (following guide applies to XP classical view): 

1) Right-click the icon for your machine (usually located on your Desktop and called “My Computer”) 

2) choose Properties there. 

3) Then, open the Advanced tab and click the Environment Variables button.

In short, your path is:

    My Computer ‣ Properties ‣ Advanced ‣ Environment Variables

In this dialog, you can add or modify User and System variables. To change System variables, you need non-restricted access to your machine (i.e. Administrator rights).

Another way of adding variables to your environment is using the set command:

Open the Command Prompt

Goto your Start Menu. Start > All Programs > Accessories > Command Prompt

Type into the Command Prompt window:

    set path=%path%;C:\Python27\
    set path=%path%;C:\Python27\scripts

And hit enter.  The above method may not be sticky and you may need to set the windows environment 
To make this setting permanent, you could add the corresponding command line to your autoexec.bat. msconfig is a graphical interface to this file. I think that's what the first gui method above does. In short it's best to use the gui method above.

 This info is from:

    http://docs.python.org/2/using/windows.html#setting-envvars

There are microsoft links at that page with more detail.

### Run python at the commandline (cmd on windows)

    python --version

should now return the python version.

"easy_install.exe" is in the scripts dir on windows. When you type 'easy_install' windows should find it. So should linux systems.

We use easy_install for maintaining python packages. 

Then use "easy_install requests" for instance, to install whatever packages are missing when you try running the first tests. 

They will be
- requests
- psutil (if it fails because you don't have minxw or gcc compiler installed on windows: use one of the installers at https://code.google.com/p/psutil/downloads/list to install a precompiled binary. Use one for python 2.7 and 32-bit or 64-bit depending on whether your OS is 32-bit or 64-bit.

- paramiko. Most people won't need ** Paramiko is only used for multi-machine tests, and probably only at 0xdata!** I had mingw gcc installed on windows, and paramiko/pycrypto successfully installed via "easy_install paramiko".  If you don't have a compiler installed, there is more discussion below on a precompiled binary.
- maybe one or two more... you'll be able to tell, trying to run test.py

### Just fixed so we are compatible with latest 'requests' now, not old rev
Anuj Kumar had tried using our python with the latest requests package, rather than the rev we required. That highlighted that it was time to fix our incompatibility with the latest requests package.
I have updated to match the latest python requests package version 1.1.0. We are no longer compatible with 0.14.2 now. YOU MUST UPGRADE YOUR REQUESTS. All test*py everywhere (including junit.py) will fail until you do.

do this:

    sudo easy_install --upgrade requests

or as root

    easy_install --upgrade requests

NOTE the '--upgrade' is required. If you just do 'easy_install requests' it will reinstall the old version.

Alternatively you can upgrade to the version I tested today with:

    sudo easy_install requests==1.1.0

if you have installed pip, you can check your version with

    pip freeze | grep requests

To install pip if you want:

    sudo easy_install pip

or as root:
   easy_install pip

### Paramiko is only used for multi-machine testing at 0xdata. Most people won't need.

### Issues that might happen with paramiko (compiling)
psutil and paramiko may require easy_install to do some compilation, so you should have gcc installed. If you are on windows and don't want to deal with having a compiler available, there is a binary for psutil available from google that can be used that works. paramiko is unix specific for doing ssh/ftp to remote machines for multi-machine testing. We only support that in a linux/unix/mac environment.

If you're installing paramiko on a Mac OS X, see this page..You need Xcode

    http://osxdaily.com/2012/07/10/how-to-install-paramiko-and-pycrypto-in-mac-os-x-the-easy-way/

Paramiko has had problems installing on mac environments. Make sure you have the right setup to compile.
there's a crypto package that gets compiled that can be a problem.

Note that everything works in linux hosted on a VirtualBox environment if you go that route.

Paramiko on windows apparently can work:

    http://vijaymurthy.blogspot.com/2011/03/installing-paramiko-for-windows.html

I have done windows by installing the mingw gcc but that's a lengthy install. It's faster to install the PyCrypto executable as described in the prior link. MAKE SURE YOU PICK THE RIGHT binary..for example you want python 2.7 and windows 32 bit or 64 bit...from here. Cliffc has shown this works on a 32-bit windows machine.


pycrypto-2.3.win32-py2.7.exe http://arquivos.victorjabur.com/python/modules/pyxmlsec-0.3.0.win32-py2.7.exe [545 Kb] [Python 2.7] [32 bit] [JUN 08, 2011]


pycrypto-2.3.win-amd64-py2.7.exe http://arquivos.victorjabur.com/python/modules/pycrypto-2.3.win-amd64-py2.7.exe [572 Kb] [Python 2.7] [64 bit] [JUN 08, 2011]


    http://www.voidspace.org.uk/python/modules.shtml#pycrypto

You should then be able to do "easy_install paramiko" and no compile should be needed.

To make sure you have the right version of python, type this at the commandline (windows: run cmd). (not cygwin!)

    python

you'll get back something like this (windows example)

    Python 2.7.3 (default, Apr 10 2012, 23:24:47) [MSC v.1500 64 bit (AMD64)] on win32


### Installing paramiko on windows, pre-compiled PyCrypto binaries are available
	
There are precompiled binaries from 2011 here, which should be fine?

    http://blog.victorjabur.com/2011/06/08/modules-python-library-compiled-for-windows-32-and-64-unofficial-windows-binaries-for-python/

pycrypto-2.3.win32-py2.7.exe http://arquivos.victorjabur.com/python/modules/pyxmlsec-0.3.0.win32-py2.7.exe [545 Kb] [Python 2.7] [32 bit] [JUN 08, 2011]

pycrypto-2.3.win-amd64-py2.7.exe http://arquivos.victorjabur.com/python/modules/pycrypto-2.3.win-amd64-py2.7.exe [572 Kb] [Python 2.7] [64 bit] [JUN 08, 2011]


Then easy_install should work:

    easy_install paramiko

Otherwise may need to do this:

    Download paramiko package from: http://www.lag.net/paramiko/
    extract paramiko package
    start a command line terminal from the extracted paramiko package, run "python setup.py install". 

I've never had to do this, but it's the standard low level way to install a package distribution.

I'm leaving an old stackoverflow post here for reference to the windows issues, but you shouldn't have to look here:

    http://stackoverflow.com/questions/2964658/installing-paramiko-on-windows


### Verify the versions of your python packages

At the command line (Using cmd window in windows should work, if you did a windows python install correctly with PATH environment variable updated) 

    pip freeze

returns on my windows machine. pcrypto was installed as a dependency for paramiko.

    paramiko==1.13.0
    psutil==2.0.0
    pycrypto==2.6.1
    requests=2.2.1

You can uninstall a package:

    easy_install -m requests

Interestingly this command will not upgrade your python package to a latest version, if already installed

    easy_install <packagename>

You have to

    easy_install --upgrade <packagename>

see this url for details:

    http://packages.python.org/distribute/easy_install.html#upgrading-a-package

### Running tests
build.sh has to be run currently in hexbase (it will fail if run elsewhere)
it runs a unit test, under python (which takes care of cloud building)

    python py/junit.py

as part of the build (it builds a h2o.jar in build dir that everything uses)

You can also run that test on it's own, say in the 'py' dir

    python junit.py

stdout and stderr files are saved in a 'sandbox' dir below your current dir, always. 
stack traces, notably will get dumped there.
and 'commands.log" is a history of all json requests sent to h2o by the test.

The remainder of the tests use the python unittest framework, and tests have some boilerplate structure that is repetitive. They share code in hexbase/py with files that start with h2o*.py. The main ones being h2o.py and h2o_cmd.py. These create a level of abstraction above the json requests/responses, for the tests to operate at. Don't need to understand this to run things.

Then you can go into hexbase/py

    python test.py

To minimize typing I recommend aliasing python to py with

    alias py=python 

in your .bashrc or equivalent.

py/sandbox is your friend. Although now we do an effective grep of interesting stuff after or during a test run

commands.log is there and shows the json urls sent to h2o.

If you really want to see what's going on in test, it pays to be able to understand the info printed when you add a '-v' arg to 

    python test.py -v

If you want to see what happens if the browser gets some urls during some tests, you can add a '-b'

    python test.py -v -b

    python test.py -b

build_cloud() inside a tests specifies how many jvms are built on the local host.  

After that, you can explore tests in these dirs:

    h2o/py/testdir_single_jvm

    h2o/py/testdir_multi_jvm

    h2o/py/testdir_hosts

The tests in testdir_single_jvm all create a single jvm on the local host.

The tests in testdir_multi_jvm all create multiple jvms on the local host (usually 3)

#### Advanced
The tests in testdir_hosts use json config files to selectively start h2o on multiple machines. A number of parameters are configurable in the pytest_config-kevin.json file with your username in it instead of 'kevin'

The test uses the one in the local directory that matches the pattern with your username.

You can also specify a specific config file with

    python test.py -cj 172.json

for instance. this runs something on 192.168.1.172.json

The config files have things like username/password (0xdiag/0xdiag), and ip addresses for machines, and java heap sizes, etc.

#### Using windows boxes as target machines for the python tests (h2o nodes)
If you're adventuresome:
https://github.com/0xdata/h2o/wiki/Cygwin:--windows-cygwin-for-a-python-multi-machine-target-node

### Access to datasets

The hdfs file system requires permissions to be right. we typically use hduser (password hduser) as the user when running h2o to get access to hdfs, if you're testing that access mechanism. the user 0xdiag also exists, with 0xdiag password.

The hdfs home node at 0xdata is 192.168.1.151
We also had a MapR filesystem running on 192.168.1.171, but I think I shut it down.

This hdfs access issue will be hidden from you if you use the python tests, but if you start h2o jars yourself, on other machines, you'll need to be hduser, so you can get hdfs access correct

/home/0xdiag/datasets is a common folder on all machines for using import_folder with the tests. Anyone can access those.

And you can always 'Upload' from anywhere you have access to.

### Installing R on ec2 machine that runs python (not h2o targets)

Need to add something for installing R on client machines that are not EC2.

(point to the right pem file here)

    # this is the machine running jenkins
    ssh -i ~/.ec2/keys/0xdata_Big.pem ubuntu@23.23.182.217


2.14.1 is missing paste0
you'll need a >2.15 version  
get the key

     sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E084DAB9

add to /etc/apt/sources.list (don't corrupt it!
save the old one

     sudo cp /etc/apt/sources.list /etc/apt/sources.list.old

     sudo vi /etc/apt/sources.list

add this. This apparently distributes 3.0 of R, which is a significant release. Unlike other 2.x releases, you will need to re-install all packages after jumping to 3.0. The install.packages listed below should be sufficient for use with H2O and doing comparisons.

     deb http://cran.stat.ucla.edu/bin/linux/ubuntu precise/ 

you need the security also, like this on ubuntu

    sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys E084DAB9 

or refer to here for ubuntu install procedures

    http://cran.r-project.org/bin/linux/ubuntu/

then

    sudo apt-get update
    sudo apt-get upgrade

    sudo apt-get install r-base
    # go into R to see that it installed
    R

    # if you try to install RCurl without libcurl
    ERROR: configuration failed for package 'RCurl'



background reading:http://www.omegahat.org/RCurl/FAQ.html

    # need to do this before the RCurl install
    sudo apt-get install libcurl4-openssl-dev
    locate libcurl



Apparently h2o-dev Rcmd testing needs newer libcurl. This will install 7.36 rather than 7.22
Don't do this for ubuntu 14.04..already at 7.35.0 for ubuntu 14.04

    sudo add-apt-repository ppa:costamagnagianfranco/ettercap-stable-backports
    sudo apt-get update
    sudo apt-get install curl
    curl --version
    curl-config --version

was:

    # curl --version
    curl 7.22.0 (x86_64-pc-linux-gnu) libcurl/7.22.0 OpenSSL/1.0.1 zlib/1.2.3.4 libidn/1.23 librtmp/2.3
    Protocols: dict file ftp ftps gopher http https imap imaps ldap pop3 pop3s rtmp rtsp smtp smtps telnet tftp 
    Features: GSS-Negotiate IDN IPv6 Largefile NTLM NTLM_WB SSL libz TLS-SRP 


is currently: (everywhere)

    # curl --version
    curl 7.36.0 (x86_64-pc-linux-gnu) libcurl/7.36.0 OpenSSL/1.0.1 zlib/1.2.3.4 libidn/1.23
    Protocols: dict file ftp ftps gopher http https imap imaps ldap ldaps pop3 pop3s rtsp smtp smtps telnet tftp 
    Features: AsynchDNS GSS-Negotiate IDN IPv6 Largefile NTLM NTLM_WB SSL libz TLS-SRP 
to download source and compile (if libcurl was updated from ubuntu base install, is this needed because of static linking)


per http://cran.r-project.org/doc/manuals/r-release/R-admin.html#Installation
(as root. umask is 0022 for read/execute by everyone)
The latest release (2015-04-16, Full of Ingredients) R-3.2.0.tar.gz 
what's new: http://cran.stat.ucla.edu/doc/manuals/r-release/NEWS.html

Make sure xorg-dev is installed first, otherwise "X11 headers/libs are not available"

    apt-get install xorg-dev -y
    apt-get install zlibc zlib1g zlib1g-dev
not enough?
checking if zlib version >= 1.2.5... no
checking whether zlib support suffices... configure: error: zlib library and headers are required

apparently that gets me zlib 1.2.3.4
root@mr-0x10:~/R_dev.3.2.1/R-devel# dpkg -l | grep zlib
ii  zlib1g                                   1:1.2.3.4.dfsg-3ubuntu4                             compression library - runtime
ii  zlib1g:i386                              1:1.2.3.4.dfsg-3ubuntu4                             compression library - runtime
ii  zlib1g-dev                               1:1.2.3.4.dfsg-3ubuntu4                             compression library - development
ii  zlibc                                    0.9k-4.1                                            An on-fly auto-uncompressing C library


    wget http://cran.stat.ucla.edu/src/base/R-3/R-3.2.0.tar.gz
    gunzip R-3.2.0.tar.gz
    tar -xvf R-3.2.0 
    cd R-3.2.0
    ./configure
    make
    make check
    make install


Testing post 3.2.0 R:

    Optional use of libcurl (version 7.28.0 from Oct 2012 or later) for Internet access:

    capabilities("libcurl") reports if this is available.
    libcurlVersion() reports the version in use, and other details of the "libcurl" build including which URL schemes it supports.
    curlGetHeaders() retrieves the headers for http://, https://, ftp:// and ftps:// URLs: analysis of these headers can provide insights into the ‘existence’ of a URL (it might for example be permanently redirected) and is so used in R CMD check --as-cran.
    download.file() has a new optional method "libcurl" which will handle more URL schemes, follow redirections, and allows simultaneous downloads of multiple URLs.
    url() has a new method "libcurl" which handles more URL schemes and follows redirections. The default method is controlled by a new option url.method, which applies also to the opening of URLs via file() (which happens implicitly in functions such as read.table.)
    When file() or url() is invoked with a https:// or ftps:// URL which the current method cannot handle, it switches to a suitable method if one is available.



Apparently need to install.packages("devtools") for some reason 

needs "XML" and "rversions" packages installed

which apparently needs this 

    sudo apt-get update
    sudo apt-get install libxml2-dev

Probably want these for liblinear etc

    sudo apt-get -y install libblas3gf
    sudo apt-get -y install liblapack3gf
    sudo apt-get -y install liblapack-dev

In my home directory (don't do R_LIB_USERS if setting up jenkins...per-job setting doesn't want to be overriden)

.Rprofile

    options(repos = "http://cran.stat.ucla.edu")

.Renviron

    R_LIBS_USER="~/.Rlibrary"


The preferred way to setup the R environment and install necessary packages is now

    cd ~/h2o/py/testdir_release
    ./Rsetup.sh -f


**The following old info is probably not needed if you use Rsetup.h -f**

If you want to install the following packages in R in the site-library for R, you may need to be sudo, if you get this message (or use a personal library)

    Installing package(s) into ‘/usr/local/lib/R/site-library’
    (as ‘lib’ is unspecified)
    Warning in install.packages("RCurl") :
      'lib = "/usr/local/lib/R/site-library"' is not writable
    Would you like to use a personal library instead?  (y/n

This seems like a classic R issue, and the details vary by platform (Windows/Mac etc)
By default, if lib is not specified by the install.packages(), R tries to install to the first library in the result from .libPaths(). For me:

    .libPaths()
    [1] "/usr/local/lib/R/site-library"  "/usr/local/lib/R/site-library"
    [3] "/usr/lib/R/library"


It appears that installing to "/usr/local/lib/R/site-library" requires root permission. Instead, I'm going to give my user (jenkins) write permission to that folder. If the h2oWrapper stuff is done in an interactive session, the user might be prompted to install it in another writeable library.


Also, you may want to create a .Rprofile file before you start R, to specify the default cran repo, so it doesn't prompt you on each install. I use ucla. Put this in a .Rprofile file:

    # Set CRAN mirror to a default location
    options(repos = "http://cran.stat.ucla.edu")

then do these in R, one at a time. 


These first 3 are required, along with a good R 3.0.1 install, to successful do a H2O 'make'
    install.packages("RCurl")
    install.packages("rjson")
    install.packages("statmod")    

    install.packages("xts")
    install.packages("randomForest")
    install.packages("glmnet")
    install.packages("gbm")

Test your R installation with

    cd h2o/R
    R
    source ("H2OTestComparison.R")

Running the new R tests on jenkins, I ran into this problem (where they tried to install packages

    Installing package into ‘/usr/local/lib/R/site-library’
    (as ‘lib’ is unspecified)
    Warning in install.packages(wrapPath, repos = NULL, type = "source") :
      'lib = "/usr/local/lib/R/site-library"' is not writable
    Error in install.packages(wrapPath, repos = NULL, type = "source") : 
      unable to install packages

Fix was to create a /var/lib/jenkins/.Renviron for jenkins with this, to avoid the global repo. Need on any jenkins machine that runs R (not the ones that are h2o-only). Jenkins home dir is /var/lib/jenkins

    R_LIBS_USER="~/.RLibrary"
     

### psutil may need python2.7-dev ?

The next step may need Python.h first, to do the psutil upgrade

    sudo apt-get install python2.7-dev

may need to make sure the python psutil is up to date

    sudo easy_install --upgrade psutil

### things to add for errors during h2o make
doing make

    apt-get install python-sphinx

(sphinx-doc not required? see http://sphinx-doc.org/install.html )

### pdflatex?

     sudo apt-get install texlive-base texlive-fonts-extra texlive-fonts-recommended texlive-latex-recommended

#### details
this is not enough

    dpkg -l | grep texlive
    ii  texlive-base                                2009-15                                 TeX Live: Essential  programs and files
    ii  texlive-binaries                            2009-11ubuntu2                          Binaries for TeX Live
    ii  texlive-common                              2009-15                                 TeX Live: Base component
    ii  texlive-doc-base                            2009-2                                  TeX Live: TeX Live documentation
    ii  texlive-latex-base                          2009-15                                 TeX Live: Basic LaTeX packages
    ii  texlive-latex-base-doc                      2009-15                                 TeX Live: Documentation files for texlive-latex-base
    ii  texlive-luatex                              2009-15                                 TeX Live: LuaTeX packages


175 MB for this install

    sudo apt-get install texlive-latex-base

but that's not enough..you get

    make -C R PROJECT_VERSION=2.7.0.99999 BUILD_NUMBER=99999 1> target/logs/r_build.log
    Converting Rd files to LaTeX ...........
    Error in texi2dvi(file = file, pdf = TRUE, clean = clean, quiet = quiet,  : 
       unable to run 'pdflatex' on 'Rd2.tex'
    Error in running tools::texi2pdf()
    make[2]: [build_rh2o] Error 1 (ignored)
    cp: cannot stat `h2o_package.pdf': No such file or directory

texlive-fonts-extra is 106 MB
this might be the needed package. make worked after I installed it

(I compared one system that was working vs one that wasn't)

on ubuntu, it might just be

    texlive-base
    texlive-fonts-extra

I think it gets these 9 installed. This might be the minimal set.

    ii  texlive-base                                2009-15                                 TeX Live: Essential programs and files
    ii  texlive-binaries                            2009-11ubuntu2                          Binaries for TeX Live
    ii  texlive-common                              2009-15                                 TeX Live: Base component
    ii  texlive-doc-base                            2009-2                                  TeX Live: TeX Live documentation
    ii  texlive-fonts-extra                         2009-10ubuntu1                          TeX Live: Extra fonts
    ii  texlive-fonts-extra-doc                     2009-10ubuntu1                          TeX Live: Documentation files for texlive-fonts-extra
    ii  texlive-latex-base                          2009-15                                 TeX Live: Basic LaTeX packages
    ii  texlive-latex-base-doc                      2009-15                                 TeX Live: Documentation files for texlive-latex-base
    ii  texlive-luatex                              2009-15                                 TeX Live: LuaTeX packages


I think it worked when these were the prior 12 installed, I'm not sure which ones texlive-base cause to be installed

    dpkg -l | grep texlive
    ii  texlive-base                                2009-15                                             TeX Live:     Essential programs and files
    ii  texlive-binaries                            2009-11ubuntu2                                      Binaries for TeX Live
    ii  texlive-common                              2009-15                                             TeX Live: Base component
    ii  texlive-doc-base                            2009-2                                              TeX Live: TeX Live documentation
    ii  texlive-extra-utils                         2009-10ubuntu1                                      TeX Live: TeX auxiliary programs
    ii  texlive-fonts-extra                         2009-10ubuntu1                                      TeX Live: Extra fonts
    ii  texlive-fonts-recommended                   2009-15                                             TeX Live: Recommended fonts
    ii  texlive-generic-recommended                 2009-15                                             TeX Live: Recommended generic package
    ii  texlive-latex-base                          2009-15                                             TeX Live: Basic LaTeX packages
    ii  texlive-latex-extra                         2009-10ubuntu1                                      TeX Live: LaTeX supplementary packages
    ii  texlive-latex-recommended                   2009-15                                             TeX Live: LaTeX recommended packages
    ii  texlive-pictures                            2009-15                                             TeX Live: Graphics packages and programs

Finally got make to work after installing these

Some of the *-recommended might not be needed. I installed in this order until it worked

    sudo apt-get install texlive-base texlive-fonts-extra texlive-fonts-recommended texlive-latex-recommended 
    sudo apt-get install texinfo

    sudo apt-get install texlive-generic-recommended # not needed

make also requires these R packages. Best to use "h2o/py/test_release/Rsetup.sh -f"

    make build_rjar 1> target/logs/rjar_build.log
    make -C R PROJECT_VERSION=2.7.0.99999 BUILD_NUMBER=99999 1> target/logs/r_build.log
    Converting Rd files to LaTeX ...........

    ERROR: dependencies ‘RCurl’, ‘rjson’, ‘statmod’ are not available for package ‘h2o’
    * removing ‘/home/kevin/h2o/R/tmp_build/h2o’
    tar (child): h2o_2.7.0.99999_R_x86_64-pc-linux-gnu.tar.gz: Cannot open: No such file or directory
    tar (child): Error is not recoverable: exiting now
 

### Bower (makefile) Don't do this any more!

Shouldn't need these two if you installed per above
Definitely don't mess up the nice ppa'ed latest version nodejs with this!!

    # sudo apt-get install nodejs
    # sudo apt-get install npm

    sudo npm install bower -g

### Installing numpy/scipy/statsmodels

The normal apt-get install of scipy/numpy doesn't get you the most recent first. Have to pip install

    sudo apt-cache search liblapack.so
    liblapack3gf - library of linear algebra routines 3 - shared version
    libatlas3gf-base - Automatically Tuned Linear Algebra Software, generic shared

I do this

    sudo apt-get install libblas3gf -y
    sudo apt-get install libblas-doc -y
    sudo apt-get install libblas-dev -y

    sudo apt-get install liblapack3gf -y --reinstall
    sudo apt-get install liblapack3gf-base -y --reinstall
    sudo apt-get install liblapack-doc -y --reinstall
    sudo apt-get install liblapack-dev -y --reinstall
 
    sudo ln -s /usr/lib/liblapack.so.3gf /usr/lib/liblapack.so.3
    sudo ln -s /usr/lib/libblas.so.3gf /usr/lib/libblas.so.3

    On one machine I was missing these links (the libRlapack.so and libRblas.so)

    mr-0xb4:/usr/lib# ls -ltr | grep libR
    lrwxrwxrwx  1 root root           13 Jul  1 13:10 libR.so -> R/lib/libR.so
    lrwxrwxrwx  1 root root           34 Jul  2 21:49 libRlapack.so -> /usr/local/lib/R/lib/libRlapack.so
    lrwxrwxrwx  1 root root           38 Jul  2 21:49 libRblas.so -> /usr/local/lib/R/lib/R/lib/libRblas.so

    # don't use this any more??
    # sudo apt-get -y install python-numpy python-scipy python-matplotlib python-pandas python-nose

    # just use this?
    pip install -U pip
    pip install -U numpy
    pip install -U scipy
    pip install -U scikit-learn
    pip install -U pandas
    pip install -U statsmodels
    # hank wanted to use this: http://stanford.edu/~mwaskom/software/seaborn/installing.html#installing
    pip install -U seaborn


### Gradle ...what version?

I notice the default ubuntu gradle install I get is rev 1.something
The gradle build I have actually was built with java 1.6 it's so old.

Tom says it doesn't matter: that gradlew gets the version it wants.

saw this announce of Gradle 2.4

#### Gradlew 2.4 Don't do this!

The Gradle team is pleased to announce the release of Gradle 2.4. Check it out at http://gradle.org/downloads.

The big story for Gradle 2.4 is the improved performance.
While it's not unusual for a new Gradle release to be the fastest Gradle yet, Gradle 2.4 is significantly faster.
Many early testers of Gradle 2.4 have reported that overall build times have improved by 20% up to 40%.

There are two main components to the improved performance; general configuration time optimizations,
and the class reuse with the Gradle Daemon.
As such, using the Gradle Daemon now provides an even greater performance advantage.

If you are using Gradle to build native code (e.g. C/C++), the news gets even better with the introduction of parallel compilation.

Memory consumption has also been reduced when compiling Java source code with Java 7 and 8, which can significantly improve compile times for large Java projects.

I would probably install a ppa on ubuntu
https://launchpad.net/~cwchien/+archive/ubuntu/gradle

looks like Cheng-Wei Chien has a PPA for up to 2.4..with the last one always installing latest/greatest

Ubuntu 12.04.3 has an old version of Gradle (1.0-milestone-3 from September 2011) installed by default.  To upgrade to a later version of Gradle, you can use Cheng-Wei Chien's PPA for Gradle at https://launchpad.net/~cwchien/+archive/gradle by issuing the following commands:

    sudo add-apt-repository ppa:cwchien/gradle
    sudo apt-get update

Then, to install Gradle 1.6, 1.7, 1.8, 1.9, 1.10, 1.11, 2.0, 2.1, 2.2, 2.3 or 2.4 you would run a command like:

    sudo apt-get install gradle-2.2

Or, to install the latest version

    sudo apt-get install gradle-ppa

 
I'm wondering if I should do this on our ubuntu systems and whether h2o3 gradlew works with whatever gradle version is installed.



## pip and setuptools

spencer clued me into a useful pip install thing..forcing reinstall
you have to use it with upgrade to get the reinstall

i.e.

    pip install pip --upgrade --force-reinstall

will reinstall the latest pip (or any python package for that matter)
I'm thinking maybe we want people to install the latest setuptools also,

doing both the pip install and upgrade (we should warn that the default platform builds, like for 

    apt-get install python-pip

you don't get the latest pip and have to do

    pip install pip --upgrade

I like the reinstall, because it makes sure everything's clean and you can see the version.
setuptools is platform dependent install see here: https://pypi.python.org/pypi/setuptools
platform dependent ways of installing pip are at https://pip.pypa.io/en/latest/installing.html

on ubuntu

    sudo apt-get install python-pip
    pip install pip --upgrade

I suppose on ubuntu
at-get install python-setuptools
should work

not sure what version you get
better to do

Note that you will may need to invoke the command with superuser privileges to install to the system Python:

    wget https://bootstrap.pypa.io/ez_setup.py -O - | sudo python

And it's all different if you have virtualenv or private place for python packages?
 
also we should note that this is all just for python 2.7
python 3.0 instructions are different

as they say
"
On Linux, pip will generally be available for the system install of python using the system package manager, although often the latest version will be unavailable.
"


I just did this on mr-0xf1 and mr-0xf2

and kicked off the mapr 4.1 jenkins build

and I think it's running. didn't fully pass yet, but seems to be doing okay (where it failed with bdist_wheel command problem to setup.py for h2o package before)

   apt-get install python-pip
   pip install pip --upgrade --force-reinstall

   wget https://bootstrap.pypa.io/ez_setup.py -O - | sudo python
   pip install  setuptools --upgrade

I would go so far as saying these commands MUST return these versions, otherwise the python h2o package isn't supported
 

    pip --version
    pip 7.0.3 from /usr/local/lib/python2.7/dist-packages (python 2.7)

    easy_install --version
    setuptools 17.0
 
then

    pip install wheel --upgrade --force-reinstall

We don't test any other versions. So it's guessing, if we say other versions are supported
 