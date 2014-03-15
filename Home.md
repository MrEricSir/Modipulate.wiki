## What is all this?

Modipulate is a library to help software developers modipulate music with code. Intended for aural administration only. Product is free; results guaranteed or triple your money back.

## Should I use it?
This library is unstable. So far, it's only known to compile on Windows and Ubuntu.

## How do I use it?

First, grab a snapshot of the code with git:

    git clone git://github.com/MrEricSir/Modipulate

To build the library, see [[Building Modipulate]].

Documentation of the C API is [here](http://mrericsir.github.com/Modipulate/doc/c/).

## License
Modipulate is licensed as LGPL 3 or newer. 
Modipulate includes a copy of libmodplug, which is public domain. Modifications to libmodplug by and for this project are also licensed under the public domain.


## Features

Here's where we are at now.

### Current features
* Play MOD, IT, and similar music formats (via a modified libmodplug)
* Audio output using PortAudio for minimum latency
* Per-channel effects
* Callbacks for pattern, note, and row events
* Two APIs: C/C++ and Lua
* Includes cool demos using the [LÖVE](http://love2d.org/) game engine

### In progress
* Open Sound Control (OSC) interface
* Switch from libmodplug to libopenmpt

### Future goals
* Allow multiple mods to be played
* Real-time music data manipulation
* Wrappers for other languages (Python, Java, etc.)