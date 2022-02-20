## 1. Installing Node.js and package manager
### Option 1: Download from site
Download and install a version of [Node.js](https://nodejs.org/en/download/) for your system
### Option 2: Install from command window
#### Windows
Install Node.js and npm (package manager) with the following command
```
$ cinst nodejs.install
```
#### Linux
Find the install command for your linux version on this [page](https://nodejs.org/en/download/package-manager/#alternatives-3)
#### Mac
Run the following command to update Homebrew, which will make sure you get the latest version available
```
$ brew update
```
Install Node.js and npm (package manager) with the following command
```
$ brew install node
```

## 2. How to check whether installation worked
Open a command prompt (or Powershell) and run the following command
```cmd
$ node -v
```
You should get a version number as response, for example:
```cmd
v16.1.0
```
Do the same for the packet manager npm included in the node installation
```cmd
$ npm -v
```
You should again get a version number as response, for example:
```
7.20.3
```

## 3. Creating a project
### Creating projectfolder
Create a empty folder for your project, either using your file explorer or command line <br>
Open a command window and navigate to the created folder
```
$ cd [path-of-created-folder]
```
Example:
```
$ cd C:\Users\WiredSpast\Documents\MyExtension
``` 
### Initializing a new project
With the command window set to the new folder run the following command to initialize a new project
```
$ npm init
```
Follow the steps of the initialization process

## 4. Install the G-Node Extension API as a dependency
Run the following command
```
$ npm install gnode-api
```
## 5. Create a javascript file
Create the file index.js inside of the folder

Now you are all set to begin [creating you're extension](https://github.com/WiredSpast/G-Node/wiki/Extension-base)