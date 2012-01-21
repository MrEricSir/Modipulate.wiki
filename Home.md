# Modipulate home page

## What is all this?

Modipulate is a library to help software developers modipulate music with code. Intended for aural administration only. Product is free; results guaranteed or triple your money back.

## Should I use it?
This library is unstable. So far, it's only known to compile on Ubuntu Natty using Waf (or the [CodeLite IDE](http://www.codelite.org/).)

## License
Modipulate is licensed as LGPL 3 or newer. 
Modipulate includes a copy of libmodplug, which is public domain. Modifications to libmodplug by and for this project are also licensed under the public domain.


## Features

Here's where we are at now.

### Current features
* Play MOD music and similar formats (via a modified libmodplug)
* Audio output using PortAudio for minimum latency
* Get various info about the song
* Mute individual channels
* Change volume
* Get callbacks on pattern, beat, and note events
* Can be loaded and used from [LÖVE](http://love2d.org/)
* Works with existing LÖVE sound and audio libraries
* Native code (C++) with Lua interface
* Several demos

### Near-term goals
* Set/get tempo offset and tempo override

### Long-term goals
* Allow multiple mods to be played/mixed
* Add many more functions/callbacks
* Develop a stable C interface and provide a Lua wrapper for use with LÖVE
