This page provides information on how to install and use the ThunderUI, a web based interface for the Thunder application framework.

# Table of Contents
* [Dependencies](#dependencies)
* [Build Instructions](#build-instructions)
  * [Install npm](#install-npm)

# Dependencies

* Thunder (see **"Thunder (Desktop) Build"** from https://github.com/WizzerWorks/Thunder **README.md**)
* Node.js version 14.16.1 LTS (https://nodejs.org/en/)
* npm version 6.14.12

# Build Instructions

These instructions are for the Ubuntu 18.04 LTS 64-bit Linux platform.

## Install npm

npm is installed with Node.js. Install version 14.16.1 using the following commands.

~~~~
sudo apt update
curl -sL https://deb.nodesource.com/setup_14.x | sudo bash -
sudo apt -y install nodejs
~~~~

Check the versions of Node.js and npm:

~~~~
$ node -v
**v14.16.1**
$ npm -v
**6.14.12**
~~~~
