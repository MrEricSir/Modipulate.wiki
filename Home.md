Modipulate allows manipulation of games through mod music; and the other way around.

**Note:** This library is currently not stable. So far, it's only known to compile on Ubuntu Natty using the [CodeLite IDE](http://www.codelite.org/). 

### Current features
* Play MOD music and similar formats (via a modified libmodplug)
* Turn individual channels on/off (incomplete)
* Get callbacks on pattern and note changes
* Can be loaded and used from [LÖVE](http://love2d.org/)
* Very simple demo (must be run from command line)

### Near-term goals
* Per-beat callback
* Set/get tempo offset and tempo override
* Make channels mute when disabled
* Test with LÖVE sound/audio

### Long-term goals
* Allow multiple mods to be played/mixed
* Add many more functions/callbacks
* Develop a stable C interface and provide a Lua wrapper for use with LÖVE

### License
Modipulate is licensed as LGPL 3 or better.
LibModPlug (hacks included!) is the public domain.