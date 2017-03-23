# Compatible API with Pico-8

## Audio

API | Python | Lua
------------ | ------------- | -------------
sfx | :red_circle: | :red_circle:
music | :red_circle: | :red_circle:

## Cart Data

API | Python | Lua
------------ | ------------- | -------------
cartdata | :red_circle: | :red_circle:
dget | :red_circle: | :red_circle:
dset | :red_circle: | :red_circle:

## Graphics

API | Python | Lua
------------ | ------------- | -------------
camera | :white_check_mark: | :white_check_mark:
circ | :white_check_mark: | :white_check_mark:
circfill | :white_check_mark: | :white_check_mark:
clip | :white_check_mark: | :white_check_mark:
cls | :white_check_mark: | :white_check_mark:
color | :white_check_mark: | :white_check_mark:
cursor | :red_circle: | :red_circle:
fget | :white_check_mark: | :white_check_mark:
flip | :red_circle: | :red_circle:
fset | :white_check_mark: | :white_check_mark:
line | :white_check_mark: | :white_check_mark:
print | :white_check_mark: (px8_print) | :white_check_mark:
pal | :white_check_mark: | :white_check_mark:
palt | :white_check_mark: | :white_check_mark:
pget | :white_check_mark: | :white_check_mark:
print | :white_check_mark: | :white_check_mark:
pset | :white_check_mark: | :white_check_mark:
rect | :white_check_mark: | :white_check_mark:
rectfill | :white_check_mark: | :white_check_mark:
sget | :white_check_mark: | :white_check_mark:
spr | :white_check_mark: | :white_check_mark:
sspr | :white_check_mark: | :white_check_mark:

## Input

API | Python | Lua
------------ | ------------- | -------------
btn | :white_check_mark: | :white_check_mark:
btnp | :white_check_mark: | :white_check_mark:

## Map

API | Python | Lua
------------ | ------------- | -------------
map | :white_check_mark: (spr_map) | :white_check_mark:
mget | :white_check_mark: | :white_check_mark:
mset | :white_check_mark: | :white_check_mark:

## Math

API | Python | Lua
------------ | ------------- | -------------
rnd | :white_check_mark: | :white_check_mark:
flr | :white_check_mark: | :white_check_mark:
ceil | :white_check_mark: | :white_check_mark:
cos | :white_check_mark: | :white_check_mark:
sin | :white_check_mark: | :white_check_mark:
atan2 | :white_check_mark: | :white_check_mark:
sqrt | :white_check_mark: | :white_check_mark:
abs | :white_check_mark: | :white_check_mark:
sgn | :white_check_mark: | :white_check_mark:
band | :white_check_mark: | :white_check_mark:
bor | :white_check_mark: | :white_check_mark:
bxor | :white_check_mark: | :white_check_mark:
bnot | :white_check_mark: | :white_check_mark:
shl | :white_check_mark: | :white_check_mark:
shr | :white_check_mark: | :white_check_mark:
sub | :white_check_mark: | :white_check_mark:

## Memory

API | Python | Lua
------------ | ------------- | -------------
cstore | :red_circle: | :red_circle:
memcpy | :red_circle: | :red_circle:
memset | :red_circle: | :red_circle:
reload | :red_circle: | :red_circle:

## Peek Poke

API | Python | Lua
------------ | ------------- | -------------
stat | :red_circle: | :white_check_mark:
peek | :red_circle: | :red_circle:
poke | :red_circle: | :red_circle:


## Specific Lua functions

API  | Lua
------------ | -------------
add | :white_check_mark:
del | :white_check_mark:
min | :white_check_mark:
max | :white_check_mark:
mid | :white_check_mark:
foreach | :white_check_mark:
count | :white_check_mark:
all | :white_check_mark:

## Pico-8 compatibility

The version of LUA in Pico-8 has some [differences](https://gist.github.com/josefnpat/bfe4aaa5bbb44f572cd0) with the original one.

Lua features | Compatibility
------------ | ------------- 
Compound assignment operators | :white_check_mark:
Single line shorthand for if then else operator | :red_circle:
Not Equal To | :red_circle:

GFX: :white_check_mark: 

MUSIC: :red_circle:
