Modipulate allows manipulation of games through mod music; and the other way around.

**Note:** This library is currently not stable. So far, it's only known to compile on Ubuntu Natty using the [CodeLite IDE](http://www.codelite.org/). 

### Current features
* Play MOD music and similar formats (via a modified libmodplug)
* Turn individual channels on/off
* Get callbacks on pattern and note changes
* Can be loaded and used from [LÖVE](http://love2d.org/)
* Very simple demo (must be run from command line)

### Near-term goals
* Use internal cache to speed up callbacks
* Callback for every beat
* Set/get tempo offset

### Long-term goals
* Add many more functions/callbacks
* Develop a stable C interface and provide a Lua wrapper for use with LÖVE

### License
Modipulate is licensed as LGPL 3 or better.
LibModPlug (hacks included!) is the public domain.