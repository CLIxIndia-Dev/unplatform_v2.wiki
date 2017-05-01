# Bundling scripts
The build scripts fetch and build all of the tools and sub-packages that are required for `unplatform` to work. This includes:

1. [qbank](https://github.com/CLIxIndia-Dev/qbank-lite).
2. [Content player](https://github.com/CLIxIndia-Dev/content_player).
3. [Open assessments player](https://github.com/CLIxIndia-Dev/OpenAssessmentsClient).
4. [Police Quad](https://github.com/CLIxIndia-Dev/policequad).
5. [Run kitty run](https://github.com/CLIxIndia-Dev/biomechanic).
6. [Physics video player](https://github.com/CLIxIndia-Dev/physics-video-player).
7. [Open story tool](https://github.com/CLIxIndia-Dev/open-story-tool).
8. [Turtle blocks](https://github.com/CLIxIndia-Dev/turtle-blocks).
9. [Audio record tool](https://github.com/CLIxIndia-Dev/audio-record-tool).

# Installing dependencies
The build scripts assume that certain software is installed on your build system. Many of these packages come pre-installed on OS X and Linux, but may not be. Some packages are Windows-specific and can be ignored for other platforms. Because the main target platform is Windows, this section will assume you are setting up a Windows build system.

## Required software
- 32bit Windows VM or machine. (64bit is okay if your target platform supports it)
- [OpenSSL for Windows](https://slproweb.com/download/Win32OpenSSL-1_1_0b.exe).
  - You might have to add this to your path...to test that, in command prompt if you can type `openssl` then it works properly.
- [Visual Studio C++ Compiler for Python 2.7](https://www.microsoft.com/en-us/download/details.aspx?id=44266).
- [Visual Studio C++ Redistributable](https://www.microsoft.com/en-us/download/details.aspx?id=29).
- [Python 2.7](https://www.python.org/downloads/release/python-2713/).
- [Git for Windows](https://github.com/git-for-windows/git/releases/download/v2.10.1.windows.1/Git-2.10.1-32-bit.exe).
- [Node.js](https://nodejs.org/dist/v4.6.0/node-v4.6.0-x86.msi).
- [Yarn](https://yarnpkg.com/docs/install/).
- [Zip for Windows](http://gnuwin32.sourceforge.net/packages/zip.htm).
- Virtualenv: `pip install virtualenv`
- [Virtualenv wrapper](https://github.com/davidmarble/virtualenvwrapper-win/).

## Packages for Ubuntu
Make sure that you `apt-get` install the following packages:

- lib32z1-dev
- libxslt1-dev
- python-dev
- zlib1g-dev
- libssl-dev
- libxml2-dev
- libffi-dev

## Installing dependencies
Once you have the above software installed, you need to install the python dependencies (preferably into a virtual environment):

```
pip install -r requirements.txt
```

# Running the build script
You need to bundle on the target deployment platform. For example, to get a Windows bundle, you run `build_script_win32_ssl.sh` on Windows. After cloning / updating the repository:

```
git pull
cd scripts\build_scripts
build_script_win32_ssl.sh
```

After the bundling is done (~10 minutes for a first-time build), the final `zip` file appears in `bundle\unplatform_vX.X.X_win32_ssl.zip`.

Note that the for transfer size reasons, ideally you have no ePubs in your `modules/` directory when running the build script, otherwise they will get included in the `zip` file and potentially create a 1GB+ file.

# Updating the qbank executable
Because the build scripts automatically fetch the latest `qbank` bundle from [this github repo](https://github.com/CLIxIndia-Dev/qbank-lite-bundles), in order to update the `qbank` version included with `unplatform`, you need to bundle `qbank` separately and push the bundle to that repository.

Follow the instructions [here](https://github.com/CLIxIndia-Dev/qbank-lite/wiki/Bundling-qbank) to do that.

# Versioning
We try to follow [semver](https://semver.org/) when updating `unplatform`. Please make sure you update the `version` value in [package.json](https://github.com/CLIxIndia-Dev/unplatform_v2/blob/57e17f31868095ce1519d6e0ac1a34891b28c7f8/package.json#L3), as well as make a tag and update [CHANGENOTES.md](https://github.com/CLIxIndia-Dev/unplatform_v2/blob/57e17f31868095ce1519d6e0ac1a34891b28c7f8/CHANGENOTES.md) when releasing a new version.