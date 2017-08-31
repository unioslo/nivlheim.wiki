# Roadmap

## Improvements

* Information about client certificates should be stored in the database instead of as files. This will make certificate management easier, and allow the cgi scripts to look up the certificate in use and make decisions (e.g. blacklists).

## Compatibility

* We need configuration and scripts for building Debian (.deb) packages, as well as a place to host them.

* There is a Windows version of the client underway. At Uni of Oslo we are using a client written in Powershell. It needs some clean up before it can be released into this project.

## New features

* A Powershell script that can use VMware PowerCLI to extract information from vCenter and feed it into Nivlheim. A working version of this is already in use at the University of Oslo. This way, Nivlheim can know about VMware ESXi hosts, as well as augment its information about machines that are VMs.

* We need a machine readable status page that can be used by monitoring systems to determine the overall health of the system.

## Development environment

* Document how to best set up a local development environment.

* Continuous Integration. A system that automatically builds new RPM packages when there's a new commit to the master branch. We already have a half-automated solution based on Jenkins in place right now, but there is some work needed to make it available to people outside of USIT. This also ties into finding a better place to host the RPM package repository.