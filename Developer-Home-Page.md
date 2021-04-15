This page provides information on how to install and use the ThunderUI, a web based interface for the Thunder application framework.

# Table of Contents
* [Dependencies](#dependencies)
* [Build Instructions](#build-instructions)
  * [Install npm](#install-npm)
  * [Download Source](#download-source)
  * [Setup Build Environment](#setup-build-environment)
  * [Build](#build)
* [Local Execution](#local-execution)

# Dependencies

* Thunder (see **"Thunder (Desktop) Build"** from https://github.com/WizzerWorks/Thunder **README.md**)
* Node.js version 14.16.1 LTS (https://nodejs.org/en/)
* npm version 6.14.12

# Resources

* [Install Node.js 14 on Ubuntu 20.04/18.04 & Debian 10/9](https://computingforgeeks.com/install-node-js-14-on-ubuntu-debian-linux/)

# Build Instructions

These instructions are for the Ubuntu 18.04 LTS 64-bit Linux platform.

## Install npm

npm is installed with Node.js. Install version 14.16.1 using the following commands.

~~~~
$ sudo apt update
$ curl -sL https://deb.nodesource.com/setup_14.x | sudo bash -
$ sudo apt -y install nodejs
~~~~

Check the versions of Node.js and npm:

~~~~
$ node -v
**v14.16.1**
$ npm -v
**6.14.12**
~~~~

## Download Source

Retrieve the source:

~~~~
$ git clone git@github.com:WizzerWorks/ThunderUI.git
~~~~

## Setup Build Environment

To get started run:

~~~~
$ cd ThunderUI
$ npm install
~~~~

## Build

To build a release version of ThunderUI please run:

~~~~
$ npm run build
~~~~

This will update the "dist/bundle.js" package.

# Local Execution

To run a local copy of ThunderUI (for development purposes),

1. Update the host in _**.env.local**_ to point to the IP address of your local device.
2. Next run:

~~~~
$ npm start
~~~~

This will build a local version of ThunderUI (with sourcemaps) and open up a browser window pointing to this local version.

Additionally, a watcher is initiated that will rebuild ThunderUI every time a change is made in the **src** folder.
Note: manual browser refresh will still be required.