The API is available for Python/Lua.
  * [Graphics](#graphics)
    + [camera](#camera)
    + [circ](#circ)
    + [circfill](#circfill)

# Graphics

## camera

`camera([x, y])`

Set the camera position

## circ

`circ(x, y, r, [col])`

Draw a circle in 'x/y' coordinate with the radius 'r' and the color 'col'.

## circfill

`circfill(x, y, r, [col])`

Draw a filled circle in 'x/y' coordinate with the radius 'r' and the color 'col'.

[[https://j.gifs.com/nZl3GE.gif]]

## clip([x, y, w, h])

Set a screen clipping region where:
* x/y are the coordinate
* w is the width
* h is the height

## cls()

Clear the screen.

## color(col)

set default color

## ellipse(x, y, rx, ry, [col])

draw ellipse

## ellipsefill(x, y, rx, ry, [col])

draw filled ellipse

## fget(n, [f])

get values of sprite flags

## fset(n, [f], v)

set values of sprite flags

## line(x0, y0, x1, y1, [col])

draw line

## pal(c0, c1)

Switch the color c0 to color c1.

## palt(col, t)

Set the transparency for color 'col', where 't' is a boolean

## pget(x, y)

Get the pixel color in x/y coordinate

## print(str, [x, y, [col]])

print string

## pset(x, y, col)

Set the pixel color with the value 'col' in x/y coordinate

## rect(x0, y0, x1, y1, [col])

draw a rectangle

## rectfill(x0, y0, x1, y1, [col])

draw filled rectangle

[[https://j.gifs.com/76MGDr.gif]]

## sget(x, y)

get spritesheet pixel colour

## spr(n, x, y, [w, h], [flip_x], [flip_y])

draw sprite

## sset(x, y, [col])

set spritesheet pixel colour

## sspr(sx, sy, sw, sh, dx, dy, [dw, dh], [flip_x], [flip_y])

draw texture from spritesheet

## trigon(x1, y1, x2, y2, x3, y3, [col])

draw trigon

# Keyboard Input

## btn([i, [p]])

get button i state for player p

## btnp([i, [p]])

only true when the button was not pressed the last frame; repeats every 4 frames after button held for 15 frames

# Mouse input

# Map

## map(cel_x, cel_y, sx, sy, cel_w, cel_h, [layer]) [Python: **spr_map**]

Draw map; layers from flags; sprite 0 is empty

## mget(x, y)

Get a map value

## mset(x, y, v)

Set a map value

# Math

# Memory [**WIP**]
# Palettes [**WIP**]
# Cart Data [**WIP**]