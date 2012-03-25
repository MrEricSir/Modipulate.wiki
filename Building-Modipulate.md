# Building Modipulate

Once you've grabbed the source code, this page explains how to build it.

## Windows

* We we build Modipulate and associated libraries with Visual Studio 2010.
If you don't have Visual Studio, download [Visual Studio Express 2010](http://www.microsoft.com/visualstudio/en-us/products/2010-editions/visual-cpp-express)

* Download and install the [DirectX SDK](http://www.microsoft.com/downloads/details.aspx?displaylang=en&FamilyID=3021d52b-514e-41d3-ad02-438a3ba730ba)

* Install the Lua SDK **TODO**

* Download [the PortAudio sources.](http://www.portaudio.com/download.html)  The easiest way to build PortAudio is with  [CMake and VisualStudio.](http://portaudio.com/docs/v19-doxydocs/compile_cmake.html)

* **TODO**

## Ubuntu

The following has been tested on Ubuntu Oneiric.

Install the required packages:

    sudo apt-get install python libportaudio2 portaudio19-dev

Install optional packages:

    sudo apt-get install liblua5.1-0 liblua5.1-0-dev

Run Waf to configure and build:

    ./waf configure
    ./waf

If you'd like to hack on the code, a project file for [CodeLite](http://www.codelite.org) is included.

## OS X

**TODO**