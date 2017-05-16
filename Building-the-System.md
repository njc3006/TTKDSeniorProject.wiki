In order to convert our system's source code from something that is human-maintainable to something that is browser-runnable, the system must first first be built. These instructions will assume you are using a windows-based machine because our system is designed to run on a windows-based machine.

The build process requires a few dependencies in order to work:

* Node.JS and NPM (Node Package Manager)
* Gulp (We use this program to actually build the UI)
* Bower (This manages dependencies for the UI)
* Python (this is included in the `python_dist.zip` file in the `scripts/` folder)

# Installing the build dependencies

## Installing Node.JS
Before the UI can be built, Node.JS, a core dependency must be installed. The latest version can be found [here](https://nodejs.org/en/download/). Follow any on-screen instructions to finish the install process, and you will have Node.JS and NPM installed. Be sure to install version 6 or greater.

## Installing Gulp
With Node.JS and NPM installed, installing Gulp is a relatively straightforward affair. Perform the following actions to install gulp on your machine:

1. Open a CMD prompt (Depending on how you installed Node.JS, you may need to run as an administrator).
2. Enter the following command: `npm install -g gulp`

## Installing Bower
Installing Bower is almost exactly the same process as installing Gulp above. Perform the following steps:

1. Open a CMD prompt (Depending on how you installed Node.JS, you may need to run as an administrator).
2. Enter the following command: `npm install -g bower`


# Building the UI
With all these tools installed, we can build our user interface for use in deployment.

**IMPORTANT: Make sure any necessary configuration files have been created and saved (as per [[Configuring the System]]) before proceeding with the build process.**

In order to create a built UI, the following steps must be performed:
1. Open a CMD prompt. 
2. Run the command: `cd <installation directory of the system>\ttkd_ui`
3. Run the command: `npm install`
4. Run the command: `bower install`
5. TODO: create gulp command to package everything up
6. The output of the previous command will be in the `TODO: directory` folder 