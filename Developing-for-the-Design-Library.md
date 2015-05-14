Please read our [Contributing Guidelines](https://github.com/IBM-Watson/design-library/blob/develop/CONTRIBUTING.md) for a full understanding of the process of contributing to the Watson Design Library. Links will often have full installation instructions, please be sure to click in to them and follow the instructions posted within

## Pre Setup

Before we get started, the following items need to be installed on our computers:

1. [Vagrant](https://www.vagrantup.com/downloads.html) - Check to see if it's installed by running `vagrant -h` in your terminal
2. [VirtualBox](https://www.virtualbox.org/wiki/Downloads) - Check to see if it's installed by running `virtualbox -h` in your terminal
3. [Git](http://git-scm.com/downloads) - Check to see if it's installed by running `git --help` in your terminal

If you are on an **Apple Computer**:

1. [Homebrew](http://brew.sh/) - Check to see if it's installed by running `brew -h` in your terminal
2. [NVM](https://github.com/creationix/nvm) - Install by running `brew install nvm` in your terminal.
3. Run `touch ~/.bash_profile`, then `open ~/.bash_profile`. This will create and open a file that allows your terminal to be set up. If you know you are running a different terminal, open that terminal's profile file (for instance, ZSH's file is `~/.zshrc`).
4. Add the following to your `~/.bash_profile` file: `export NVM_DIR=~/.nvm` `source $(brew --prefix nvm)/nvm.sh`, each on separate lines. Save the file, close your terminal, and restart it.
5. [Node.js](https://nodejs.org/) - Install by running `nvm install v0.10` in your terminal.
6. Add `nvm use v0.10` on a new line to the same file you edited in Step 3. Save, close, and re-open your terminal
7. [Bower](http://bower.io/) - Check to see if it's installed by running `bower -h`

If you are on a **Windows Computer**

1. [NVM for Windows](https://github.com/hakobera/nvmw)
2. [Node.js](https://nodejs.org/) - Install by running `nvm install v0.10` in your terminal.
3. Add `nvm use v0.10` to the same file you edited in Step 2. Save, close, and re-open your terminal
4. [Bower](http://bower.io/) - Check to see if it's installed by running `bower -h`

If you are on a **Linux Computer**

1. [NVM](https://github.com/creationix/nvm) - Check to see if it's installed by running `nvm -h`
2. Run `touch ~/.bash_profile`, then `open ~/.bash_profile`. This will create and open a file that allows your terminal to be set up. If you know you are running a different terminal, open that terminal's profile file (for instance, ZSH's file is `~/.zshrc`).
3. Add the following to your `~/.bash_profile` file: `export NVM_DIR=~/.nvm` `source $(brew --prefix nvm)/nvm.sh`, each on separate lines. Save the file, close your terminal, and restart it.
4. [Node.js](https://nodejs.org/) - Install by running `nvm install v0.10` in your terminal.
5. Add `nvm use v0.10` on a new line to the same file you edited in Step 2. Save, close, and re-open your terminal
6. [Bower](http://bower.io/) - Check to see if it's installed by running `bower -h`

## Setup

All work should be done on your own version of the Design Library and requests should be made back in to contribute.

1. [Fork and clone](https://guides.github.com/activities/forking/) this repository
2. Open the repository's folder in your terminal
3. Add this repository as a remote `git remote add upstream https://github.com/IBM-Watson/design-library.git`
4. Run `git remote -v`. You should have 2 remotes, `origin` which is your fork, and `upstream` which is this repository

## Working with the Design Guide

Work is done on the Design Library through a Virtual Machine. To get the Virtual Machine running, run the following commands from your terminal inside your repository's folder. **You should do this each time before you go to do work**.

1. `bower install` - Install Bower dependencies
2. `vagrant up` - Start the Vagrant Virtual Machine (if it's already up, that's OK)
3. `vagrant provision` - Make sure the [runner](https://github.com/ibm-watson/runner) is up to date
4. `vagrant ssh -c 'gulp'` - Run the `runner`

**Note** The first time you run `vagrant up` it may take a while. It's downloading a the core files to run. Let it finish.

**Note** If you are asked to type in your password, you will not see any indication that your password is being typed. That's OK and a security feature of the command line.

## Creating a New Branch

Whenever you want to create a new branch, run the following commands from your terminal inside your repository's folder:

1. `git checkout develop` - Move in to your Develop folder
2. `git fetch --all` - Get all updates from all remotes
3. `git pull upstream develop` - Bring in the changes from this repository's `develop` branch
4. `git push origin develop` - Put the changes on to your fork's `develop` branch
5. `git checkout -b {{branch}}` Create a new branch where `{{branch}}` is replaced with a branch name following our [Branching Model](https://github.com/IBM-Watson/design-library/blob/develop/CONTRIBUTING.md#branching-model)
6. `git push -u origin {{branch}}` Put the new branch on to your fork where `{{branch}} is replaced with the same branch name as before

Once finished, run through the [Working with the Design Guide](https://github.com/IBM-Watson/design-library/wiki/Developing-for-the-Design-Library#working-with-the-design-guide) commands