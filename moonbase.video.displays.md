_moonbase.video.displays_ is an array that contains entries for each video display. Each video display entry contains the following fields:
* _location_: An array containing the x and y coordinates of the display's location
* _size_: An array containing the width and height of the display
* _modes_: An array containing entries for each video mode that this display supports

Each video mode entry stored in the _modes_ field of a video display entry contains the following fields:
* _format_: A number representing the pixel format of the video mode. The value is based on the SDL_PIXELFORMAT_* macros defined in SDL_pixels.h
* _refreshRate_: The refresh rate of the video mode (Hz)
* _size_: An array containing the width and height of the video display mode
* _opaque_: An opaque pointer value used internally by SDL