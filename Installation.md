# Installation

This guide covers the installation of Port locally, so you can start creating your own data donation studies!

## Installation Guide Pre-requisites

Before installing Port, make sure you have the following software installed:

- Python: It is a programming language required by Port.
- Node.js: It is a JavaScript runtime environment required by Port. Make sure it is at least version 16
- Poetry: It is a build system for Python packages that Port uses. 

Note: The method of installing varies depending on your operating system, and is subject to change overtime.

### Linux installation

If you are using Linux, you can install Python and Node.js from the official repositories of your distribution. Here are the general steps:

1. Open your terminal.
2. Use your package manager to install Python and Node.js.
   - For example, on Ubuntu, you can run the following commands:
     ```
     sudo apt install python3 nodejs
     ```
   - The commands may vary depending on your Linux distribution.

### Mac OSX installation 

If you are using a Mac OSX, you can install Python and Node.js using the [HomeBrew](https://brew.sh/) package manager. Follow these steps:

1. Open your terminal.
2. Install HomeBrew following [instructions](https://brew.sh/)
3. Install Python and Node.js by runnning: `brew install python node`

### Windows installation 

There are two options for Windows installation:

**Option 1 (Recommended): Using Windows Subsystem Linux (WSL)**
- If you are using Windows Subsystem Linux, you can use the package manager of the Linux distribution you are using. Follow the installation instructions specific to your Linux distribution.

**Option 2: Without WSL**
- If you are not using WSL, you can download the latest versions of Python and Node.js installers and run them. Follow these steps:
1. Open your web browser.
2. Go to the Python official website ([python.org](https://www.python.org)) and download the latest version of Python for Windows. Run the installer and follow the prompts to install Python.
3. Go to the Node.js official website ([nodejs.org](https://nodejs.org)) and download the latest version of Node.js for Windows. Run the installer and follow the prompts to install Node.js.

Please note that while `Port` is not extensively tested on Windows, however, it should work just fine, you may need to perform some additional steps to get it working correctly.

### Poetry installation

To install Poetry, follow the [instructions](https://python-poetry.org/docs/#installing-with-the-official-installer) from Poetry

## Installation of Port

If you have the Pre-requisites installed the installation of Port should be straightforward. Note: Windows users, make sure you have a bash shell installed.

1. Clone the `Port` repository by running the following command in your terminal:

```
git clone https://github.com/eyra/port.git
```

2. Install the dependencies by running the following commands:

```
cd ./port
npm install
```

3. Start a local web server to run `Port` by running the following command:

```
npm run watch
```

You can now go to the browser: [`http://localhost:3000`](http://localhost:3000) and you should be greeted by a mock Port Study
