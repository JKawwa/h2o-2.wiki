### Assumption
The assumption is you want to be able to run tests on your laptop. While you'll be able to do something with just 4GB dram, typically you'll want 16GB to run big RF tests. Since we chunk data at 1Mbyte boundaries, chunk boundaries are interesting, and we tend to run with larger datasets, and some bugs only show up with larger datasets.

That said, you can also just run h2o.jars on 192.168.1.151-154, or newer/faster 192.168.1.171-175
Those 17* machines are modern 4-core i5s, with 32 GB dram. You can add a user account.

Many people just copy jars to other machines, and start a H2O cloud, and then use the browser to do testing. This assumes you want to do junit and python testing. (no details on writing junit tests.

### get setup with git
typically you'll want to put the ssh key of your machine in the git profile.

    https://help.github.com/articles/set-up-git

    https://help.github.com/articles/generating-ssh-keys

This will create 'h2o' dir (legacy: was hexbase?)

    git clone git@github.com:0xdata/h2o.git

datasets can be slow to pull. we don't update it often.

It's good to create this in parallel to 'h2o' it will be called 'datasets' dir

    git clone git@github.com:0xdata/datasets.git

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

Installing java on windows: this url may help
http://www3.ntu.edu.sg/home/ehchua/programming/howto/JDK_Howto.html#zz-1.

### Install  a 64-bit python 2.7 (**don't** on Centos: see separate wiki page)

(while I don't think we need 64-bit it's good to be aligned to everything else)

We use some features in unittest that are not available in python 2.6
so you need python 2.7.

on ubuntu

    sudo apt-get install python-setuptools python-dev build-essential

on mac

    tbd

on windows 

    they provide an msi

#### Centos details
Note that centos requires python 2.6 as default. There are instructions elsewhere if you need to install both 2.7 and 2.6 on a centos machine. No one should be using centos? so no problems.

#### Mac details
mac os x may already have python 2.7. Snow Leopard may only be python 2.6.
I've not done python on a Mac, but here's a recent page that seems to cover the bases:

    http://wolfpaulus.com/journal/mac/installing_python_osx

### Install easy_install
Install Setup Tools (this includes easy_install)

Download the egg file for your version of python (for this example, 2.7) from the Setup Tools Downloads page. 

    http://pypi.python.org/pypi/setuptools#files

To install setup tools just run the egg file like any other shell script:

    sudo sh setuptools-0.6c11-py2.7.egg

We use easy_install for maintaining python packages.

Then use "easy_install requests" for instance, to install whatever packages are missing when you try running the first tests.

They will be
- requests
- psutil (or install http://www.lfd.uci.edu/~gohlke/pythonlibs/#psutil if fails)
- paramiko. Most people won't need ** Paramiko is only used for multi-machine tests, and probably only at 0xdata!**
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


That link points to places to download installs, rather than builds, so maybe works without a compile. As he notes you pick the right version: python 2.7/64.bit which you should have installed. Verify that you really have that python with just this at the commandline:

    python

you'll get back something like this (windows example)

    Python 2.7.3 (default, Apr 10 2012, 23:24:47) [MSC v.1500 64 bit (AMD64)] on win32

### installing paramiko on windows, apparently pre-compiled binaries are available
	
Here's another suggestion from http://stackoverflow.com/questions/2964658/installing-paramiko-on-windows

Apparently this worked on windows 7

    Download 64bit PyCrypto installation package from: 
    http://www.dragffy.com/posts/ython-pycrypto-2-4-1-32-and-64-bit-windows-32x64-amdintel-installers

Then easy_install should work:

    easy_install paramiko

There are also precompiled binaries from 2011 here, which should be fine?
http://blog.victorjabur.com/2011/06/08/modules-python-library-compiled-for-windows-32-and-64-unofficial-windows-binaries-for-python/


Otherwise may need to do this:

    Download paramiko package from: http://www.lag.net/paramiko/
    extract paramiko package
    start a command line terminal from the extracted paramiko package, run "python setup.py install"


### Verify the versions of your python packages
at the command line (Using cmd window in windows should work, if you did a windows python install correctly with PATH environment variable updated) 

    pip freeze

returns on my windows machine. pcrypto was installed as a dependency for paramiko.

    paramiko==1.9.0
    psutil==0.6.1
    pycrypto==2.6
    requests=0.14.2

Apparently we currently have a dependency on requests 0.14.2. Latest should be okay for others
(should fix the dependency)

    easy_install requests==0.14.2

On Centos, apparently it needs to go back to 0.14.1 ... 0.14.2 fails

    easy_install requests==0.14.2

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

    hexbase/py/testdir_single_jvm

    hexbase/py/testdir_multi_jvm

    hexbase/py/testdir_hosts

The tests in testdir_single_jvm all create a single jvm on the local host.

The tests in testdir_multi_jvm all create multiple jvms on the local host (usually 3)

#### Advanced
The tests in testdir_hosts use json config files to selectively start h2o on multiple machines. A number of parameters are configurable in the pytest_config-kevin.json file with your username in it instead of 'kevin'

The test uses the one in the local directory that matches the pattern with your username.

You can also specify a specific config file with

    python test.py -cj 172.json

for instance. this runs something on 192.168.1.172.json

The config files have things like username/password (0xdiag/0xdiag), and ip addresses for machines, and java heap sizes, etc.


### Access to datasets

The hdfs file system requires permissions to be right. we typically use hduser (password hduser) as the user when running h2o to get access to hdfs, if you're testing that access mechanism. the user 0xdiag also exists, with 0xdiag password.

The hdfs home node at 0xdata is 192.168.1.151
We also had a MapR filesystem running on 192.168.1.171, but I think I shut it down.

This hdfs access issue will be hidden from you if you use the python tests, but if you start h2o jars yourself, on other machines, you'll need to be hduser, so you can get hdfs access correct

/home/0xdiag/datasets is a common folder on all machines for using import_folder with the tests. Anyone can access those.

And you can always 'Upload' from anywhere you have access to.
