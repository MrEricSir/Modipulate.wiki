## What is all this?

Modipulate is a library to help software developers modipulate music with code. Intended for aural administration only. Product is free; results guaranteed or triple your money back.

## Should I use it?

Let's say you're making a game or some other interactive piece that has music.  As the experience gets more intense, you want to turn up the tempo of the music and song add some extra beats.  You also want to know when these music events happen so you can trigger game events or exciting eye candy in response to the rhythm.

If that sounds like you, try Modipulate today!

Note: The API is not currently stable, and hasn't been tested much.  Some hacking may be required.

## How do I use it?

First, grab a snapshot of the code with git:

    git clone git://github.com/MrEricSir/Modipulate

If it's your first time at Modipulate Club, you'll want to read the following documentation:

* [[Building Modipulate]]
* [[Getting started with Modipulate]]
* [C API generated documentation](http://mrericsir.github.com/Modipulate/doc/c/).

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