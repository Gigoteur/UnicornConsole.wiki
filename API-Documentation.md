The API is available for Python/Lua.
  * [Graphics](#graphics)
    + [camera](#camera)
    + [circ](#circ)
    + [circfill](#circfill)
    + [clip](#clip)
    + [cls](#cls)
    + [color](#color)
    + [ellipse](#ellipse)
    + [ellipsefill](#ellipsefill)
    + [fget](#fget)
    + [font](#font)
    + [line](#line)
    + [mode](#mode)
    + [pal](#pal)
    + [palt](#palt)
    + [pget](#pget)
    + [print](#print)
    + [pset](#pset)
    + [rect](#rect)
    + [rectfill](#rectfill)
    + [sget](#sget)
    + [spr](#spr)
    + [sset](#sset)
    + [sspr](#sspr)
    + [trigon](#trigon)
  * [MAP](#map)
    + [map](#map)
    + [mget](#mget)
    + [mset](#mset)
  * [Noise](#noise)
    + [noise](#noise)
    + [noise_set_seed](#noise_set_seed)
  * [Math](#math)
  * [Memory](#memory)
  * [Mouse Input](#mouse_input)
  * [Palettes](#palettes)
  * [Cart Data](#cart_data)

# Graphics

## camera

`camera([x, y])`

Set the camera position.

* _x_/_y_ are the coordinates to set the camera, and they could be optional (in this case, 0/0 will be used)

## circ

`circ(x, y, r, [col])`

Draw a circle:
*  _x_/_y_ are the coordinates
* _r_ is the radius of the circle
* _col_ is the color of the circle

## circfill

`circfill(x, y, r, [col])`

Draw a filled circle:
*  _x_/_y_ are the coordinates
* _r_ is the radius of the circle
* _col_ is the color of the circle

[[https://j.gifs.com/nZl3GE.gif]]

## clip

`clip([x, y, w, h])`

Set a screen clipping region where:
* x/y are the coordinate
* w is the width
* h is the height

## cls

Clear the screen.

## color

`color(col)`

set default color

## ellipse

`ellipse(x, y, rx, ry, [col])`

Draw an ellipse

## ellipsefill

`ellipsefill(x, y, rx, ry, [col])`

draw filled ellipse

## fget

`fget(n, [f])`

get values of sprite flags

## font

`font(name)`

Change the font policy ("pico8", "bbc", "cbmII", "appleII")

## fset

`fset(n, [f], v)`

set values of sprite flags

## line

`line(x0, y0, x1, y1, [col])`

draw line

## mode

`mode(width, height, [aspect_ratio])`

Change the screen mode resolution dynamically.

* width and height are in pixels
* aspect ratio is an optional floating point value defining the shape of the viewport. 1.0 is square, 2.0 is twice as wide as it is high. So you can now write cinemascope games :-)

## pal

`pal(c0, c1)`

Switch the color c0 to color c1.

## palt

`palt(col, t)`

Set the transparency for color 'col', where 't' is a boolean

## pget

`pget(x, y)`

Get the pixel color in x/y coordinate

## print

`print (str, [x, y, [col]])`
[Python: **px8_print**]

Display a string on the screen

## pset

`pset(x, y, col)`

Set the pixel color with the value 'col' in x/y coordinate

## rect

`rect(x0, y0, x1, y1, [col])`

draw a rectangle

## rectfill

`rectfill(x0, y0, x1, y1, [col])`

draw filled rectangle

[[https://j.gifs.com/76MGDr.gif]]

## sget

`sget(x, y)`

get spritesheet pixel colour

## spr

`spr(n, x, y, [w, h], [flip_x], [flip_y])`

Draw a sprite:
* _n_ is the sprite number
* _x_/_y_ are the coordinate
* _w_ and _h_ specify how many sprites wide to blit and are 1/1 values by default
* _flip_x_ to flip horizontally the sprite
* _flip_y_ to flip vertically the sprite

Color 0 will be transparent by default (see [palt](https://github.com/Gigoteur/PX8/wiki/API-Documentation#palt)


## sset

`sset(x, y, [col])`

set spritesheet pixel colour

## sspr

`sspr(sx, sy, sw, sh, dx, dy, [dw, dh], [flip_x], [flip_y])`

draw texture from spritesheet

## trigon

`trigon(x1, y1, x2, y2, x3, y3, [col])`

draw trigon

# Keyboard Input

## btn([i, [p]])

get button i state for player p

## btnp([i, [p]])

only true when the button was not pressed the last frame; repeats every 4 frames after button held for 15 frames

# Map

## map

`map(cel_x, cel_y, sx, sy, cel_w, cel_h, [layer])`

[Python: **spr_map**]

Draw map; layers from flags; sprite 0 is empty

## mget

`mget(x, y)`

Get a map value

## mset

`mset(x, y, v)`

Set a map value

# Noise

## noise

`noise(x, y, z)`

## noise_set_seed

`noise_set_seed(x)`

# Math
# Memory [**WIP**]
# Mouse input [**WIP**]
# Palettes [**WIP**]
# Cart Data [**WIP**]