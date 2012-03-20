# Modipulate home page

## What is all this?

Modipulate is a library to help software developers modipulate music with code. Intended for aural administration only. Product is free; results guaranteed or triple your money back.

## Should I use it?
This library is unstable. So far, it's only known to compile on Ubuntu using Waf (or the [CodeLite IDE](http://www.codelite.org/).)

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
* Callbacks on pattern, note, and row events
* Send effect commands, set filters to ignore effect commands
* C-based API and Lua-based API
* Can be loaded and used from [LÖVE](http://love2d.org/)
* Works with existing LÖVE sound and audio libraries
* Native code (C++)
* Several demos

### Future goals
* Allow multiple mods to be played/mixed
* Real-time music data manipulation
* Windows and Mac support
