# Start your development... 
The following page shows all the basics in order to get started with the VALID development. It will list all the requirements and shows the basic framework we are using as well as the installation and how to update. Furthermore the most important system settings and programs are explained here from scratch. This is a more beginner orientated guide. 
If you are familar with node, frameworks and PyCharm, head to the front page of this repository --> **[Quick Start](https://github.com/VALIDproject/DyNetFlowVis)**.

_**NOTE:**_ All requirements and installations are described for the following platforms:
* ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) `Windows`
* ![#c5f015](https://placehold.it/15/c5f015/000000?text=+) `Mac OSX` 
* ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) `Linux`

If not explicitly hinted or labled, the requirement or process is equal for all three platforms.
<br />
<br />
## Requirements
### Node.js
1. Fist of all you need to install **Node.js** and along side the `npm` (Node Package Manager). Download the latest version of **Node.js** here [Node.js Download](https://nodejs.org/en/download/) and use the installer.
2. If you have **Node.js** already installed, please check that you have the minimal version required `v6.9.1`. You can check which version you have by opening a command prompt and type `node -v`. If your version is older, please update the node version. 
3. To update node, it's recommended to use the `nvm` (Node Version Manager), which can be found under the following link [Node Version Manager](https://github.com/creationix/nvm) along all installation instructions.

Special guide for ![#c5f015](https://placehold.it/15/c5f015/000000?text=+) `Mac OSX`: [Guide NVM Mac](http://mfg.fhstp.ac.at/development/webdevelopment/nvm/)

### Git Bash && || GUI
In order to pull the repository to your local machine, you need Git. It's best to install the Git GUI, which comes with a handful of great tools and visual browsing for branches. Download the installer for your platform and follow the instructions on the official site [Git GUI Installation](https://git-scm.com/downloads). 
After the installer finished, you should have Git installed globally and also the Git Bash available, which looks like this:

<img src="https://github.com/doomsayer2/hello-world/blob/master/GitBash.PNG" width="400" >
 
### IDE - Development Environment
* The prefered Development environment, which this project is configured for is PyCharm, which can be downloaded here: **[PyCharm](https://www.jetbrains.com/pycharm/download/#section=windows)**
The IDE inlcudes the TypeScript compiler as well as the SCSS compiler and other handy features like the VCS (Version Control) with Git.
* Alternatively you can use [Sublime](https://www.sublimetext.com/3) for example. 
* Or you use [Atom](https://atom.io/), but please note that the project isn't specifically configured for other IDEs except PyCharm.

### Framework specific
In order to make updates to the framework behind, you will need the two basic systems that the *Phovea* framework relies on. The first you should install is [Yeoman](http://yeoman.io/), which is basically a build tool. Install it with the following command from your command line tool _(no matter where)_:
```
npm install -g yo
```
Next you need the [Phovea-Generator](https://github.com/phovea/generator-phovea), which is used for updating the framework if needed. Install it by executing the following command in your commandline tool _(no matter where)_:
```
npm install -g github:phovea/generator-phovea
```

For ![#c5f015](https://placehold.it/15/c5f015/000000?text=+) `Mac OSX` or ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) `Linux` you might need to use `sudo`.
<br />
<br />
## Installation
Now it's time to install the latest version of *DyNetFlowVis* locally on your machine to start coding. Before you start don't forget to head over to the other guides and read how you can contribute and interact with this repository.
* For the installation open your `Git Bash` or `Terminal` and execute the following statements:
```
 git clone https://github.com/VALIDproject/DyNetFlowVis.git
 cd DyNetFlowVis
 npm install
 ```
 !! This will clone the repository `valid` to your current location, where you are in your command line. Preferably it should be your root path, e.g. for ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) `Windows` it's `C:\` !!

 _**Hint:** If `npm install` has error messages or is not doing much, change your WIFI connection or maybe some of your ports are blocked._

* Next open up PyCharm or your Editor and open the Project. Then right-click on the `package.json`, which is located in the root folder of the project and select `show npm scripts`. This will bring up a list of scripts that are handy to test or start the project and to build it once it's finished.

<img src="https://github.com/doomsayer2/hello-world/blob/master/NpmScripts.PNG" width="400" >
<br />
<br />

## Updates to framework
As we rely on a framework for easy development and advanced coding facilities, it's sometimes needed to update the framework. You don't need to to this specifically but only from time to time or if you are notified. The first command updates the workspace or plugin you are currently working with (for this repository it updates *DyNetFlowVis*):
```
yo phovea:update
```
* To update all repositories and all dependencies there is a `forEach.cmd`, which can be executed from the command line on ![#1589F0](https://placehold.it/15/1589F0/000000?text=+) `Windows`.
* For ![#c5f015](https://placehold.it/15/c5f015/000000?text=+) `Mac OSX` and ![#f03c15](https://placehold.it/15/f03c15/000000?text=+) `Linux` users exists a `forEach` file, which has to be made executable [Make File Executable](http://askubuntu.com/questions/484718/how-to-make-a-file-executable).

## [--> NEXT PAGE](https://github.com/VALIDproject/DyNetFlowVis/wiki/Before-you-start)
