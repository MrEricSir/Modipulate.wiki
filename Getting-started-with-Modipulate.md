
## Let's get this party started

Before we do anything else, we need to initialize Modipulate.

    modipulate_global_init();

Likewise, you can close Modipulate with `modipulate_global_deinit()`

Here's how to load your awesome new module into a `ModipulateSong` and press play:

    ModipulateSong song;
    modipulate_song_load("myAwesomeModule.it", &song);
    modipulate_song_play(song, 1); // 1 is play, 0 is pause


## A word on error checking

Many methods return a `ModipulateErr` value.  Nothing is wrong if the value is `MODIPULATE_ERROR_NONE`, You can check for that case easily with the `MODIPULATE_OK()` macro.

If an error occurs, you can get the error string with `modipulate_global_get_last_error_string()` and save it to your game's error log method.

Here's an example of how you might handle an error:

    if (!MODIPULATE_OK( modipulate_global_init() )) {
        logError( modipulate_global_get_last_error_string() );
        
        return;
    } 

## Callback model

Modipulate uses a callback model to send music data to your game.

For performance and thread safety all callbacks are triggered from your game's context.  During your game loop, call the following method to trigger the callbacks.  Here's a simple example:

    // Game loop
    while(true) {
        modipulate_global_update();
        
        // Your code here.
    }

## Other sources of help

Modipulate [includes several open source examples](https://github.com/MrEricSir/Modipulate/tree/master/demos) in C and other languages.

The full [Modipulate C API documentation is online.](http://mrericsir.github.io/Modipulate/doc/c/)