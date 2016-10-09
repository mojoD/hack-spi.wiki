There are a number of gl command categories.  They are:

**spawnVisualizer** - starts the SpiViz program.
**canvas** - controls the size, position and colors of the window that the graphics are displayed in.
**display shapes** - control the size, color, shape and movement of a primitive shape.

## spawnVisualizer

spawnVisualizer - was described in the last section of the wiki and it basically starts the client / server connections so that gl commands can be passed via UDP from Sonic Pi to the SpiViz Visualizer program.

## canvas

The canvas command controls the appearance of the window that will display the graphics.

```ruby
gl canvas: "Y", blend: "N", screenX: 1080, screenY: 720, posX: 10, posY: 10, title: "mojo Visualizer", bkr: 0.0, bkg: 0.0, bkb: 0.0, bka: 1.0
```

### Canvas Options

**canvas:**  "Y" to execute the canvas command.  This is available because you may want to reset the canvas programmatically.

**blend:** "Y" to set the background to blend colors with the shapes being displayed.  For example, Red combined with Green make Yellow.  If you make the canvas background color Green and draw a Red Triangle, if the canvas blend option was set to "Y" then the Red Triangle would blend colors with the Green Background and appear to be a Yellow triangle.  If the blend option was "N" the Red Triangle would appear to be Red because there was no blending of colors.
+ Default: "N"
+ Must be "Y" or "N" 