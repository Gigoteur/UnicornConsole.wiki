# Welcome to the PX8 wiki!

## Create a simple game

It is fairly easy to create a simple game with PX8.

You could create directly a P8 empty file with at least the section code (__python__ or __lua__), with the 3 functions that will be called by the engine.

* _init : Called once on startup, mainly to initialize your variables
* _update: Called once per visible frame, mainly to get keyboard input for example
* _draw: Called once per visible frame, mainly to draw things on the screen :)

```
px8 / python cartridge
version 1
__python__

def _init():
  pass

def _update():
  pass

def _draw():
  px8_print("Hello World", 40, 64, 1)
```

You can test it with:
```
./px8 -s 4 demos/helloworld/helloworld.p8
```

And normally you will be able to see:

![](https://github.com/Gigoteur/PX8/raw/master/demos/helloworld/helloworld-screenshot.png)

### Draw me a rectangle

In order to draw a simple rectangle on the screen, we will use the 'rect' function, by providing the top left and bottom right coordinates. Let's add that in the draw function:
```
def _draw():
    px8_print("Hello World", 40, 64, 1)
    rect(30, 50, 90, 80, 7)
```

The last parameter is the color value, by default from 0 to 15 (you could add more colors, let's see that later), from the following [palettes](https://github.com/Gigoteur/PX8/tree/master/sys/assets/palettes). By default we are using the pico8 [palette](https://github.com/Gigoteur/PX8/blob/master/sys/assets/palettes/pico-8.gpl), so 7 is for 'white':

![](https://github.com/Gigoteur/PX8/raw/master/demos/helloworld/helloworld-screenshot-1.png)

### Draw me a sprite

### Draw me a crab

### Move a crab

### Add a background

### Handle collision

## Use huge MAP

## Dynamically MAP generation

## Use a physical engine

It is simple with Python support to use for example the [Pymunk](http://www.pymunk.org/en/latest/) physical engine.

Please check the example in the [demos](https://github.com/Gigoteur/PX8/tree/master/demos/pymunk) directory.

![](http://i.imgur.com/1Cykf86.gif)
![](http://i.imgur.com/ySLiMqp.gif)