The API is available for all plugins, but some are still in development.

# Cart Data [WIP]

## cartdata(id)

open cart data named id (once per execution!)

## dget(idx)

get number at index

## dset(idx, val)

set number at index to value

# Graphics

## camera([x, y])

set camera position

## circ(x, y, r, [col])

draw circle

## circfill(x, y, r, [col])

draw filled circle

[[https://j.gifs.com/nZl3GE.gif]]

## clip([x, y, w, h])

set screen clipping region

## cls([col])

clear screen; col = clear color

## color(col)

set default color

## cursor(x, y)

set cursor and CR/LF margin position

## ellipse(x, y, rx, ry, [col])

draw ellipse

## ellipsefill(x, y, rx, ry, [col])

draw filled ellipse

## fget(n, [f])

get values of sprite flags

## flip()

flip screen back buffer (30fps)

## fset(n, [f], v)

set values of sprite flags

## line(x0, y0, x1, y1, [col])

draw line

## pal(c0, c1, [p])

switch colour 0 to colour 1; p = 0 = draw palette; p = 1 = screen palette

## palt(col, t)

set transparency for colour to t (bool)

## pget(x, y)

get pixel colour

## print(str, [x, y, [col]])

print string

## pset(x, y, [col])

set pixel colour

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

# Input

## btn([i, [p]])

get button i state for player p

## btnp([i, [p]])

only true when the button was not pressed the last frame; repeats every 4 frames after button held for 15 frames

# Map

## map(cel_x, cel_y, sx, sy, cel_w, cel_h, [layer])

draw map; layers from flags; sprite 0 is empty

## mget(x, y)

get map value

## mset(x, y, v)

set map value


# Palettes
