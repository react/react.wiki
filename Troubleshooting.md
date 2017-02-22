
# Trouble Shooting Guide
A general troubleshooting guide for the React JS project.

## Building
Troubleshooting for build related issues, generally encountered by contributors.

### Windows 7x64
These issues/solutions have been validated to work on Windows 7 however there's a good chance they will also work on Windows 8; we just can't say for sure at the moment.

__Symptoms__
Module dependency 'contextify' fails to build during 'npm install' due to issues with missing Python executable and/or C/C++ compilers, libs, SDK etc...

__Assessment__
contextify uses node-gyp to build some platform dependent components, this requires that you have the necessary build tools installed. 

__Solution__
The node-gyp github page has some information that will get you most of the way to a working build [node-gyp](https://github.com/TooTallNate/node-gyp)

However, having worked through this on a Win 7x64 machine there are some minor tweaks to the process that should be highlighted. Below are steps taken to get the build working.

1. Follow the [node-gyp Windows Installation Instructions](https://github.com/TooTallNate/node-gyp) but make sure you install [Visual Studio Express 2013](https://www.visualstudio.com/en-us/products/visual-studio-express-vs.aspx) 
and not the 2010 version. 
2. Once all of the node-gyp installations are complete, make sure your windows updates have all be installed via the standard windows update program.
3. A reboot is probably a good idea if not already mandated by windows update.
4. Set the following system environment variable: GYP_MSVS_VERSION=2013

go ahead and run the install again, you should be all set now.

### Ubuntu

1. Install npm:
    <br><code>$sudo apt-get install npm</code>

   Install babel
    <br><code>$npm install -g babel</code>
    <br><code>$npm install -g babel-cli</code>

2. Create a folder for react and go into it. Type the following command:
    <br><code>$npm init</code>
   
3. To add dependencies:
    <br><code>$npm install webpack --save</code>
    <br><code>$npm install webpack-dev-server --save</code>

    <br><code>$npm install react --save</code>
    <br><code>$npm install react-dom --save</code>

4. Install Node JS and check the version of NodeJS that is installed.
    <br><code>$curl -sL https://deb.nodesource.com/setup_7.x | sudo -E bash -</code>
    <br><code>$sudo apt-get install nodejs</code>

To run webpack, just the 'webpack' command doesn't work with ubuntu. The command needed to run webpack is 'node_modules/.bin/webpack' which has to be run from the module loaders folder which will be created in the folder you are working in.
Example:
    <br><code>cd module_loaders</code>
    <br><code>$node_modules/.bin/webpack</code>