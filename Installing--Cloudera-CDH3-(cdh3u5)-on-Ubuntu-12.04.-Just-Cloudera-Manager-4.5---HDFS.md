This is a bit of a Frankstein since there isn't an official Cloudera release for Ubuntu 12.04 LTS.
There is a 'Maverick" release (3 Ubuntu versions before the 12.04 "Precise" release) that seems to work.

You don't want to use the automated install through Cloudera Manager for at least two reasons. It doesn't seem to give you the selectivity to limit the downloading. It tries to download all packages. It also installs oracle java 1.6, which is preferred, but that takes a long time. They say anything above 1.6 is okay, but they install oracle 1.6 regardless of what you have on the machine.

This assumes you know how to run cloudera manager through the browser after everything is installed and the cloudera manager server, plus cloudera manager server on all your other nodes, is running.

There are many Cloudera web pages that address these issues. These notes are very brief for redoing the install at 0xdata or home machines. You should make sure any previous hadoop, cloudera or mapr hadoop packages are fully uninstalled before doing this install. I don't know if multiple hadoop versions on a box work.

