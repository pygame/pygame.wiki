## SDL 2 Overview

An attempt to make sense of SDL 2 from the [API documents](https://wiki.libsdl.org/APIByCategory),
[tutorials](https://wiki.libsdl.org/Tutorials), and [source code](http://hg.libsdl.org/SDL).
Explicit C language jargon and code will be avoided.

Pygame will be developed for SDL 2.0.4 and later.
Version 2.0.4 is the first SDL 2 version to work properly with Surface blits.
When _SDL_ is used without a version number, assume 2.0.4.

This is an initial draft. Proper fact checking has yet to be done.

### SDL Windows

An SDL window is a display window.
When created, it has a title, size, and position.
Also, it can be visible or hidden, minimized, maximized, fullscreen, borderless, and be OpenGL.

SDL supports multiple open windows.
Each SDL window function takes a window reference as an argument.
This differs form SDL 1,
which has no need for window references since at most only one window can be open.

While in SDL 1 the only way to draw to a window's client area is to blit to a display surface, SDL 2 adds renderers.
Each SDL window can have either one renderer or one display surface associated with it.
When a window is finally destroyed, its renderer or surface becomes invalid.
A display surface cannot be reassigned to another window.
Under certain circumstances a renderer can switch windows, though it is unclear if this is advisable.

### SDL Renders

A renderer is a, possibly, hardware accelerated mechanism for copying pixel data.
A renderer can be created for a window or a surface.
A renderer is not only able to copy image data to its target, but also draw points, lines and rectangles.
The renderer is able to rotate and scale during an image copy.

The source of a renderer copy is an SDL texture.
Textures are created specifically for the renderers that use them.
More than one texture can be created for a given renderer.
When a renderer is destroyed its textures become invalid.

### SDL Textures

A texture is a video hardware surface.
All renderers take pixel data from textures.
A window renderer writes to a window's texture.
As a texture is associated with a particular renderer or window, it cannot be shared.
A blend mode and color multiplier can be set for a texture.

Texture pixel data can be accessed directly, like surface data.
As this probably slows performance, it should be done infrequently.