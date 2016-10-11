There are a number of gl command categories.  They are:

**spawnVisualizer** - starts the SpiViz program.

**canvas** - controls the size, position and colors of the window that the graphics are displayed in.

**display shapes** - control the size, color, shape and movement of a primitive 2D and 3D shapes.

## spawnVisualizer

spawnVisualizer - was described in the last section of the wiki and it basically starts the client / server connections so that gl commands can be passed via UDP from Sonic Pi to the SpiViz Visualizer program.

## Canvas

The canvas command controls the appearance of the window that will display the graphics.

```ruby
gl canvas: "Y", blend: "N", screenX: 1080, screenY: 720, posX: 10, posY: 10, title: "mojo Visualizer", bkr: 0.0, bkg: 0.0, bkb: 0.0, bka: 1.0
```

### Canvas Options

**canvas:**  "Y" to execute the canvas command.  This is available because you may want to reset the canvas programmatically.

**blend:** "Y" to set the background to blend colors with the shapes being displayed.  For example, Red combined with Green make Yellow.  If you make the canvas background color Green and draw a Red Triangle, if the canvas blend option was set to "Y" then the Red Triangle would blend colors with the Green Background and appear to be a Yellow triangle.  If the blend option was "N" the Red Triangle would appear to be Red because there was no blending of colors.
+ Default: "N"
+ Must be "Y" or "N" 

**screenX:** the width of the canvas in pixels.  This is used with screenY to set the overall size of the canvas window in which the music visualization will take place.  
+ Default: 1080
+ Must be between 0 and 1920

**screenY:** the height of the canvas in pixels.  This is used with screenX to set the overall size of the canvas window in which the music visualization will take place.  
+ Default: 720
+ Must be between 0 and 1080

**posX:** the X position on your monitor in pixels where the upper left corner of the canvas will be displayed.  For example, if it was set to 10, the canvas would start drawing 10 pixels from the far left side of the monitor.
+ default: 10
+ Must be between 0 and 1920

**posY:** the Y position on your monitor in pixels where the upper left corner of the canvas will be displayed.  For example, if it was set to 10, the canvas would start drawing 10 pixels from the top of the monitor.
+ default: 10
+ Must be between 0 and 1080

**title:** text you want to be displayed in the title bar on the top of the canvas window.  
+ default: mojo Visualizer
+ Must be between 1 and 50 characters

**bkr:** the amount of red in the background color.  The background color is made up of three color components; red, green and blue.  These three color components can be combined to make any color by changing the ratio between the 3 components.  For example:

bkr: 1.0, bkg: 0.0, bkb: 0.0 - would display a red canvas.
bkr: 0.0, bkg: 1.0, bkb: 0.0 - would display a green canvas.
bkr: 1.0, bkg: 1.0, bkb: 0.0 - would display a yellow canvas.
bkr: 0.79, bkg: 0.56, bkb: 0.83 - would display a mauve canvas.
bkr: 0.0, bkg: 0.0, bkb: 0.0 - would display a black canvas.
bkr: 1.0, bkg: 1.0, bkb: 1.0 - would display a white canvas.

+ default: 0.0
+ Must be between 0 and 1.0

**bkg:** the amount of green in the background color.  

+ default: 0.0
+ Must be between 0 and 1.0

**bkb:** the amount of blue in the background color.  

+ default: 0.0
+ Must be between 0 and 1.0

**bka:** is the alpha setting on the background color.  It controls the overall "transparency" of the color.  A setting of 0 sets the brightness to the lowest setting and a setting of 1 sets it to the highest setting.  In release 2, it is planned to control the transparency of the background.

+ default: 1.0
+ Must be between 0 and 1.0

## Display Shapes 

There are two types of primitive shapes that can be displayed in the visualizer.  They are 2D shapes and 3D shapes.

### 2D Shapes

The 2D shapes currently available are:
+ point:  draws a point.  This may be any size.
+ line: draws a line between 2 points.
+ linestrip: draws a connected group of line segments.
+ lineloop: draws a connected group of line segments that close. 
+ tri: draws a triangle.
+ tristrip: draws a connected group of triangles.
+ quad: draws a four points and connects them with lines.
+ poly: draws any number of points with lines connecting them.
+ text: draws 2D text.

### 3D Shapes

The 3D shapes currently available are:
+ cube: draws a solid or wireframe cube.
+ teapot: draws a solid or wirefame shape of a teapot.
+ sphere: draws a solid or wireframe shape of a teapot.
+ cone: draws a solid or wireframe shape of a cone.
+ torus: draws a solid or wireframe "ring" shape.
+ dodecahedron: draws a 12 faced sphere using pentagons.
+ icosahedron: draws a 20 faced sphere using triangles. 
+ octahedron: draws an 9 faced diamond shape.
+ tetrahedron: draws a pyramid shape.

### 2D Shapes Detail

Even though a shape is 2D in appearance (meaning it is flat), it is drawn in 3D space in the visualilzer.  In 3D space (Cartesian geometry), a position in that space can be defined in terms of three coordinates.  These coordinates are on the X axis, Y axis and Z axis.  The X coordinate is the position on the left to right axis, the Y coordinate is the position on the up or down axis and the Z coordinate is the position on the depth axis.  Your computer screen and therefore the SpiViz canvas only has 2 dimensions.  Therefore the Z axis or depth determines how close or far away a point appears to you.  

All 2D shapes work by drawing points in X, Y, Z space and then connecting them with lines and then filling in the resulting shape with colors or textures.  They only differ in the number of points required to draw them.  For example, a point has one point, a line has two points, a triangle has three points, etc.
Since, they all work the same way, rather than repeating the common options for each shape in this documentation, they will only be described once and you should know that to draw a different shape you will need to change then number of points you pass it.  In some shapes there will be options only applicable to that shape, so, they will be documented as such with the shape.   

### 2D Shape Common Options - Points

**p1x:** X position of a point in 3D space.  This is a ratio usually between -2 and 2.  In general, if a canvas is 1920 by 1080, then the smaller value (1080) is divided by 2 or 540 is established to be the ratio denominator.  In the canvas the exact center of the canvas is defined as X: 0, Y: 0 and Z: 0.  To draw a point on the far left hand side of the canvas in the middle, you would first determine that it would be at pixel -960 (i.e. half the screen width to the left of the center of the screen).  You would ranslate this to a ratio of -1.778 by taking the pixel position -960 and dividing it by the ratio denominator of 540 (-960 / 540 = -1.778).

+ default: 0
+ Normally between -2 and 2 depending on the ratio denominator

**p1y:** Y position of a point in 3D space.  This is calculated as a ratio much like the X position described above.  Since, the height of the canvas is usually the smaller number and therefore the ratio denominator the Y position would usually never be  

+ default: 0
+ Normally between -1 and 1 depending on the ratio denominator 

**p1z:** Z position of a point in 3D space.  Determines where in space on the Z axis the point is.  A negative number is farther away or into the screen and a positive number is closer to the viewer.  A Z position of greater than 1 will actually place the point behind the the viewers position and therefore you would no longer see it displayed on the canvas.  As the negative values got bigger it would be farther away and eventually be too small to render on the canvas and would disappear.  

+ default: 0
+ Should be between -1 and 1 

**Notes about points and shapes**

All shapes are drawn based on points.  In general, there are 16 XYZ points that can be defined to manually draw these shapes.  They are:
p1x, p1y, p1z, p2x, p2y, p2z, p3x, p3y, p3z, p4x, p4y, p4z, 
p5x, p5y, p5z, p6x, p6y, p6z, p7x, p7y, p7z, p8x, p8y, p8z, 
p9x, p9y, p9z, p10x, p10y, p10z, p11x, p11y, p11z, 
p12x, p12y, p12z, p13x, p13y, p13z, p14x, p14y, p14z, 
p15x, p15y, p15z, p16x, p16y, p16z

In addition to setting the points manually as in the following:

For complex shapes like polys, lineloops, linestrips and triangles that can have many, many points you have a number of options available for defining the points positions for the shapes:
 
+ Manually, set up the points
```ruby
gl sid: "poly1", clear: "N", shape: "poly", p1x: 0.0, p1y: 0.9, p1z: 0.0, p2x: -0.5, p2y: 0.7, p2z: 0.0, p3x: -0.7, p3y: 0.5, p3z: 0.0, p4x: -0.9, p4y: 0.0, p4z: 0.0, p5x: -0.7, p5y: -0.5, p5z: 0.0, p6x: -0.5, p6y: -0.7, p6z: 0.0, cType: "solid", scr: 1.0, scg: 0.0, scb: 0.0, sca: 1.0
```

+ Use an XYZ Array
```ruby
xyzIn = [0.0, 0.9, 0.0, -0.5, 0.7, 0.0, -0.7, 0.5, 0.0, -0.9, 0.0, 0.0, -0.7, -0.5, 0.0, -0.5, -0.7, 0.0, 0.0, -0.9, 0.0, 0.5, -0.7, 0.0, 0.7, -0.5, 0.0, 0.9, 0.0, 0.0, 0.7, 0.5, 0.0, 0.5, 0.7, 0.0]
gl sid: "poly1", clear: "N", shape: "poly", xyzArray: xyzIn, cType: "solid", scr: 1.0, scg: 0.0, scb: 0.0, sca: 1.0
```

+ Use a preprogrammed function which sets multiple points for the poly shape using the vertcalc function.  See the documentation under the unique options for the poly shape.
```ruby
gl sid: "poly1", clear: "N", shape: "poly", vertArray: "Y", vertCalc: "regPoly", numofpoints: 40, centerX: 0.0, centerY: 0.0, radius: 0.5, cType: "solid", scr: 1.0, scg: 0.0, scb: 0.0, sca: 1.0
```

Remember that shapes are drawn by taking the points and drawing lines between them and then filling the space between the points/lines with a color or texture.
  

### 2D Shape Common Options - Colors

**cType:** is the color type of the shape.  It can be a solid color, a blended color, an alpha color, a shader or a texture (image) that is shown on the shape that may or may not be tinted by the color settings.

+ default:
+ Valid values are solid, blend, alpha, shader and texture.

**scr:** Colors in the shapes use the same three Red, Green and Blue (RGB) settings as the background colors discussed in the canvas section of this documentation.  The scr is red content of the shape color.

+ default: 0.5
+ Valid values 0.0 to 1.0

**scg:** is the green content of the solid color of the shape.

+ default: 0.5
+ Valid values 0.0 to 1.0

**scb:** is the blue content solid color of the shape.

+ default: 0.5
+ Valid values 0.0 to 1.0

**sca:** is the alpha or transparency setting for the solid color the shape.  If it is less than 1.0 it will be somewhat transparent and you will be able to see other shapes if they are behind the current shape (i.e. the shape behind the current shape will have a Z value or depth that is less than the current shape).  The current shape will be somewhat transparent and be shaded based on the scr, scg and scb settings.  

+ default: 1.0 (opaque)
+ Valid values 0.0 (totally transparent to 1.0 totally opaque)

**texture:** is the texture to use.  The texture is displayed on the shape.  In Release 1 only bmp textures are supported.  The BMP images must be, 24 bit color depth and have width and height that are powers of 2.  

+ default: none
+ Must be a path to a valid BMP file

**shader:** is described at the end of this document as it is based on a completely different concept that all the color types.

### 2D Shape Common Options - Movement, Rotation & Scaling

A 2D shape can be moved around the canvas, rotated and scaled using modifier options in the gl command for the shape.

**Translating/Moving the Shape**

You can move the shape by either individually changing the position of each of the xyz points of the shape or by using the translate commands.  The translate commands move the entire shape in the X, Y and Z directions.  The first way to translate the object is by moving the X, Y and Z options as part of a live loop.  The first example shows moving the quad in all three directions each time through the loop.

```ruby
transX1 = 0; transY1 = 0; transZ1 = 0;
live_loop :translate do
  gl sid: "quad1", clear: "N", shape: "quad", cType: "solid", translateX: transX1, translateY: transY1, translateZ: transZ1, scr: 0.0, scg: 1.0, scb: 0.0, sca: 1.0
  transX1 += 0.1; transY1 += 0.1; transZ1 += 0.1;
  sleep 1
end
```

**translateX:** moves the shape using the screen ratio values in the X direction.  For example, on a canvas that was 1920 X 1080, a translateX value of 0.1 would move the shape 5.625% of the screen (1080*0.1/1920) or 108 pixels to the right.

+ default: 0
+ Normally between -2 and 2 depending on the ratio denominator 

**translateY:** moves the shape using the screen ration values in the Y direction.  For example, on a canvas that was 1920 X 1080, a translateX value of 0.1 would move the shape 10% of the screen (1080*0.1/1080) or 108 pixels towards the top of the screen.

+ default: 0
+ Normally between -1 and 1 depending on the ratio denominator 

**translateZ:** moves the shape closer or farther away (depth).  For example, a translateZ value of -0.1 would make the shape appear to 10% farther away from the viewers perspective.

+ default: 0
+ Normally between -1 and 1

The second way to move the object is to use the translater functionality.  The way that openGL is actually working is that the shapes are being drawn several times a second to the canvas.  This is known as the framerate.  Assuming a framerate of 24 frames per second this means that the shape, say a quad, is written to the canvas 24 times each second.  

This means that it could change positions, colors, shape, etc, up to 24 times per second as the options could be changed on each cycle.  Sonic Pi could not change them directly this fast but instead you can pass parameters back to the display shape rendering happening in openGL directing the options/parameters to be changed.  The Translater option is this type of option.  Using a translater option, you are instructing openGL rendering to change the X, Y or Z option by a standard rate.  For example, if you set the translaterX to 0.03 this means that 24 times a second it would move the shape 1.6878% of the screen to the right (1080*0.03/1920).  This would move it 40.5% (1.6878*24) to the right in the screen in a second.  Basically, you just set the translater options and the rendering behind the screens take care of the movement instead of controlling it in Sonic Pi.

```ruby
live_loop :translate do
  gl sid: "quad1", clear: "N", shape: "quad", cType: "solid", translaterX: 0.01, translaterY: 0.01, translaterZ: 0.01, scr: 0.0, scg: 1.0, scb: 0.0, sca: 1.0
  sleep 1
end
```

**translaterX:** instructs the renderer to move the shape at a constant rate/speed in the X direction(left/right).

+ default: 0
+ Normally values between 0.001 to 0.3 for reasonable speed 

**translaterY:** instructs the renderer to move the shape at a constant rate/speed in the Y direction(up/down).

+ default: 0
+ Normally values between 0.001 to 0.3 for reasonable speed 
 
**translaterX:** instructs the renderer to move the shape at a constant rate/speed in the Z direction(closer/farther).

+ default: 0
+ Normally values between 0.001 to 0.3 for reasonable speed 

**Scaling the Shape**

Scaling the shape can be accomplished by manually scaling the shape or using a scaler that is passed to the openGL render much like the translate functions just discussed.

The following scales the shape, by decreasing it's size by 10% each time it passes through the live loop (i.e. 1 beat).

```ruby
scaleX1= 0; scaleY1 = 0; scaleZ1 = 0;
live_loop :scale do
  gl sid: "quad1", clear: "N", shape: "quad", cType: "solid", scaleX: scaleX1, scaleY: scaleY1, scaleZ: scaleZ1, scr: 0.0, scg: 1.0, scb: 0.0, sca: 1.0
  scaleX1 -= 0.1; scaleY1 -= 0.1; scaleZ1 -= 0.1;
  sleep 1
end
```

**scaleX:** shrinks or enlarges the shape using the screen ratio values in the X direction.  For example, on a canvas that was 1920 X 1080, a scaleX value of 0.1 would enlarge the shape 5.625%.

+ default: 0
+ Normally between -2 and 2 depending on the ratio denominator 

**scaleY:** shrinks or enlarges the shape using the screen ration values in the Y direction.  For example, on a canvas that was 1920 X 1080, a scaleX value of 0.1 would enlarge the shape 10%.

+ default: 0
+ Normally between -1 and 1 depending on the ratio denominator 

**scaleZ:** has no real function on 2D shape as the shape is flat and has no depth to be scaled.

+ default: 0
+ The value doesn't matter

The following lets the openGL renders do the scaling of the shape at a constant rate:

```ruby
live_loop :scale do
  gl sid: "quad1", clear: "N", shape: "quad", cType: "solid", scalerX: 0.001, scalerY: 0.001, scalerZ: 0.001, scr: 0.0, scg: 1.0, scb: 0.0, sca: 1.0
  sleep 1
end
```

**scalerX:** instructs the openGL render to shrink or enlarge the shape using a constant screen ratio values in the X direction.  For example, on a canvas that was 1920 X 1080, a scalerX value of 0.01 would enlarge the shape 0.5625% every frame or 24 times per second if fps was 24.

+ default: 0
+ Normally between -2 and 2 depending on the ratio denominator 

**scalerY:** instructs the openGL render shrinks or enlarges the shape using a constant screen ration values in the Y direction.  For example, on a canvas that was 1920 X 1080, a scalerX value of 0.01 would enlarge the shape 1% each frame or 24 times per second.

+ default: 0
+ Normally between -1 and 1 depending on the ratio denominator 

**scalerZ:** has no real function on 2D shape as the shape is flat.

+ default: 0
+ The value doesn't matter


**Rotating the Shape**

You rotate a shape differntly than you translate a shape.  The rotateX, rotateY and rotateZ options choose which axis you want the shape to loop around.  RotateZ makes it appear to spin on the flat canvas.  RotateY makes it appear to spin from left to right.  RotateZ makes it appear to spin bottom to top.  The rotateRate option identifies how many degrees to rotate it.  You can rotate it using Sonic Pi in loops or send an option to the openGL render to rotate the shape at a constant rate.  

In rotating a shape there is another thing you need to worry about.  By default the shape will spin around the 0,0,0 center point of the screen.  This will make a shape that is not at the center of the screen (i.e. off to the left) orbit around the center point.  This is a useful capability, but, normally you would probably want the object to rotate around it's own starting point center axis (i.e. the center of the shape drawn).  To do this, you must set the options for rotcenterX, rotcenterY and rotcenterZ to the center of the shape.  This will then set the orbit center to be the center of the shape.  In this way, you can choose to have the shape spin around in place, spin around the center or spin around any center point you set using the rotcenterX, rotcenterY and rotcenterZ options.

The following example shows rotating a quad 10 degrees on the Z axis everytime through the live loop.  Since there is no rotcenter options set it will orbit around the center of the canvas.

```ruby
live_loop :scale do
  gl sid: "quad1", clear: "N", shape: "quad", cType: "solid", rotateZ: 1, rotateRate: 10.0, p1x: -1.0, p1y: -0.5, p1z: -0.1, p2x: 0.0, p2y: -0.5, p2z: -0.1, p3x: 0.0, p3y: 0.5, p3z: -0.1, p4x: -1.0, p4y: 0.5, p4z: -0.1 scr: 0.0, scg: 1.0, scb: 0.0, sca: 1.0
  sleep 1
end
```

This second example shows using the rotcenter options to the center of the shape, so, that object appears to spin around itself on the Z axis.  

```ruby
live_loop :scale do
  gl sid: "quad1", clear: "N", shape: "quad", cType: "solid", rotateZ: 1, rotateRate: 10.0, rotcenterX: -0.5, rotcenterY: 0.0, rotcenterZ: -0.1, p1x: -1.0, p1y: -0.5, p1z: -0.1, p2x: 0.0, p2y: -0.5, p2z: -0.1, p3x: 0.0, p3y: 0.5, p3z: -0.1, p4x: -1.0, p4y: 0.5, p4z: -0.1 scr: 0.0, scg: 1.0, scb: 0.0, sca: 1.0
  sleep 1
end
```

**rotateX:** chooses the X axis to rotate around.   

+ Default: 0
+ Valid values: 0, 1 

**rotateY:** chooses the Y axis to rotate around.   

+ Default: 0
+ Valid values: 0, 1 

**rotateZ:** chooses the Z axis to rotate around.   

+ Default: 0
+ Valid values: 0, 1 

**rotateRate** the number of degrees to rotate the object.

+ Default: 0
+ Valid values are -390 to 360

**rotcenterX:** the X position the object to is rotate around.

+ Default: 0
+ Normally between -2 and 2 depending on the ratio denominator 

**rotcenterY:** the Y position the object to is rotate around.

+ Default: 0
+ Normally between -1 and 1 depending on the ratio denominator 

**rotcenterZ:** the Z position the object to is rotate around.

+ Default: 0
+ Normally between -1 and 1  


### 2D Shape Common Options - Other

**sid:** is the shapeID.  It is a unique name that you assign to any shape you create in the visualizer, so, that you can update it elsewhere in the code.  

+ default:  none
+ String with no blanks.  Keep it short.

**shape:** is the type of shape you want to display.

+ Default: none
+ Valid Values: text, point, line, lineloop, linestrip, tri,      tristrip, quad, poly, cube, teapot, sphere, cone, torus,  dodecahedron, icosahedron, octahedron, tetrahedron, light 

**killtimer:** this sets a timer that is used by the kill action below.  This actually is a counter that updates each time through the openGL render (i.e. 24 times a second at a frame per second rate of 24).  Therefore, if you chose 48 for the kill timer this means that it would the shape would be displayed for 2 seconds (48/24) and then automatically kill itself.   

+ Default: 0
+ Valid Value is any positive number

**action:** an option to pass special instructions that have been programmed for the shape.  In release 1, the only valid action for a shape is "kill" which means that the shape will no longer be displayed.  Setting it back to "show" will allow it to be displayed again.

+ Default: nil
+ Valid values: kill, show

**clear:** clears the shape every render cycle (i.e. 24 times a seconds if the framerate is 24 fps).  This will cause the shape to appear to flicker.

+ Default: N
+ Valid Values: N, Y


### 2D Shape Examples and Unique Shape Options

**point:** draws a point.  This may be any size.

```ruby
gl sid: "point1", clear: "N", shape: "point", cType: "solid", psize: 1.0, scr: 1.0, scg: 0.0, scb: 0.0, sca: 1.0, p1x: -0.8, p1y: -0.4, p1z: 0.0

```

Unique options:

**psize:** sets the point size.  

+ Default: 1
+ Valid Value: any positive number


**line: draws a line between 2 points.

```ruby
gl sid: "line1", clear: "N", shape: "line", cType: "solid", scr: 1.0, scg: 0.0, scb: 0.0, sca: 1.0, p1x: 0.0, p1y: -0.4, p1z: 0.0, p2x: 0.6, p2y: -0.4, p2z: 0.0
```

Unique options:

**None**


**lines**trip: draws a connected group of line segments.

```ruby
gl sid: "linestrip1", clear: "N", shape: "linestrip", cType: "solid", scr: 1.0, scg: 0.0, scb: 0.0, sca: 1.0, p1x: 0.0, p1y: 0.9, p1z: 0.0, p2x: -0.5, p2y: 0.7, p2z: 0.0, p3x: -0.7, p3y: 0.5, p3z: 0.0, p4x: -0.9, p4y: 0.0, p4z: 0.0, p5x: -0.7, p5y: -0.5, p5z: 0.0, p6x: -0.5, p6y: -0.7, p6z: 0.0
```

Unique options:

**None**

**lineloop:** draws a connected group of line segments that 
close.

```ruby
gl sid: "lineloop1", clear: "N", shape: "lineloop", cType: "solid", scr: 1.0, scg: 0.0, scb: 0.0, sca: 1.0, p1x: 0.0, p1y: 0.9, p1z: 0.0, p2x: -0.5, p2y: 0.7, p2z: 0.0, p3x: -0.7, p3y: 0.5, p3z: 0.0, p4x: -0.9, p4y: 0.0, p4z: 0.0, p5x: -0.7, p5y: -0.5, p5z: 0.0, p6x: -0.5, p6y: -0.7, p6z: 0.0
 
```

Unique options:

**None**
 
**tri:** draws a triangle.

```ruby
gl sid: "tri1", clear: "N", shape: "tri", cType: "solid", scr: 1.0, scg: 0.0, scb: 0.0, sca: 1.0, p1x: -0.8, p1y: -0.4, p1z: 0.0, p2x: 0.0, p2y: -0.4, p2z: 0.0, p3x: 0.0, p3y: 0.6, p3z: 0.0
```

Unique options:

**None**

**tristrip:** draws a connected group of triangles.

```ruby
gl sid: "tristrip1", clear: "N", shape: "tristrip", cType: "solid", scr: 1.0, scg: 0.0, scb: 0.0, sca: 1.0, p1x: 0.0, p1y: 0.9, p1z: 0.0, p2x: -0.5, p2y: 0.7, p2z: 0.0, p3x: -0.7, p3y: 0.5, p3z: 0.0, p4x: -0.9, p4y: 0.0, p4z: 0.0, p5x: -0.7, p5y: -0.5, p5z: 0.0, p6x: -0.5, p6y: -0.7, p6z: 0.0
```

Unique options:

**None**

**quad:** draws a four points and connects them with lines.

```ruby
gl sid: "quad1", clear: "N", shape: "quad", cType: "solid", scr: 0.0, scg: 1.0, scb: 0.0, sca: 1.0, p1x: -0.5, p1y: -0.5, p1z: -0.1, p2x: 0.5, p2y: -0.5, p2z: -0.1, p3x: 0.5, p3y: 0.5, p3z: -0.1, p4x: -0.5, p4y: 0.5, p4z: -0.1
```

Unique options:

**None**

**poly:** draws any number of points with lines connecting them.  These points can be set manually by passing options, from an array or using a function.

+ Manually, set up the points
```ruby
gl sid: "poly1", clear: "N", shape: "poly", p1x: 0.0, p1y: 0.9, p1z: 0.0, p2x: -0.5, p2y: 0.7, p2z: 0.0, p3x: -0.7, p3y: 0.5, p3z: 0.0, p4x: -0.9, p4y: 0.0, p4z: 0.0, p5x: -0.7, p5y: -0.5, p5z: 0.0, p6x: -0.5, p6y: -0.7, p6z: 0.0, cType: "solid", scr: 1.0, scg: 0.0, scb: 0.0, sca: 1.0
```

+ Use an XYZ Array
```ruby
xyzIn = [0.0, 0.9, 0.0, -0.5, 0.7, 0.0, -0.7, 0.5, 0.0, -0.9, 0.0, 0.0, -0.7, -0.5, 0.0, -0.5, -0.7, 0.0, 0.0, -0.9, 0.0, 0.5, -0.7, 0.0, 0.7, -0.5, 0.0, 0.9, 0.0, 0.0, 0.7, 0.5, 0.0, 0.5, 0.7, 0.0]
gl sid: "poly1", clear: "N", shape: "poly", xyzArray: xyzIn, cType: "solid", scr: 1.0, scg: 0.0, scb: 0.0, sca: 1.0
```

+ Use a preprogrammed function which sets multiple points for the poly shape using the vertcalc function.  See the documentation under the unique options for the poly shape.
```ruby
gl sid: "poly1", clear: "N", shape: "poly", vertArray: "Y", vertCalc: "regPoly", numofpoints: 40, centerX: 0.0, centerY: 0.0, radius: 0.5, cType: "solid", scr: 1.0, scg: 0.0, scb: 0.0, sca: 1.0
```

Unique options:

**vertCalc:** names a function to call.  The only valid function in Release 1 is regPoly.  The regPoly function is passed the numofpoints, centerX, center& and the radius of the poly.  A function uses this to calculate the X, Y and Z positions of the 40 points and passes them back to the poly function to render it.


**text:** draws 2D text.

```ruby
gl sid: "text1", clear: "N", shape: "text", cType: "solid", text: "This is a test", font: "GLUT_BITMAP_TIMES_ROMAN_24", textX: 0.1, textY: 0.1, textZ: 0.0, scr: 1.0, scg: 0.0, scb: 0.0, sca: 1.0
```

Unique options:

**text:** is the string you want to display in the canvas.

+ Default: nil
+ Valid values are any character except a :

**font:** the fixed font to use for the text.

+ Default: none
+ Valid Values:
  - GLUT_BITMAP_8_BY_13
  - GLUT_BITMAP_9_BY_15
  - GLUT_BITMAP_TIMES_ROMAN_10
  - GLUT_BITMAP_TIMES_ROMAN_24
  - GLUT_BITMAP_HELVETICA_10
  - GLUT_BITMAP_HELVETICA_12
  - GLUT_BITMAP_HELVETICA_18
 
### 3D Shape Common Options

Like the 2D shapes, the 3D shapes share many common options.  All the 3D shapes support all the 2D shape color, texture. translate, rotate and scale options.  These options work in much the same way as their 2D counterparts.  The only difference is the scale option.  With a 3D object scaling on the Z axis does have an effect since the object being scaled is 3D in nature and has a depth to it unlike the 2D shape.  All objects will be rendered as solid and display the color passed through scr, scb and scg to it.  In addition, the following options are available to all 3D shapes:

**wire:** this will render the wireframe of the object that is being displayed on top of the solid 3D shape.

+ Default: N
+ Valid values: Y, N

**wirer:** the wireframe can be colored.  This is the red content of the wireframe color.

+ Default: 0.5
+ Valid values: 0.0 to 1.0

**wireg:** the wireframe can be colored.  This is the green content of the wireframe color.

+ Default: 0.5
+ Valid values: 0.0 to 1.0

**wireg:** the wireframe can be colored.  This is the blue content of the wireframe color.

+ Default: 0.5
+ Valid values: 0.0 to 1.0
  

### 3D Shape Examples and Unique Shape Options

**cube:** draws a solid or wireframe cube.  A cube is proportional in that it will always be uniform and cannot be stretched or misshapened when first rendered.  The cube is centered at the modeling coordinates origin with sides of length size.  It will always be drawn initially at origin XYZ of 0,0,0 meaning the center of the canvas.  You can place it where you need it by using the tranlate parameters to move it instead of setting specific XYZ coordinates. You can deform/stretch it using the scaleX, scaleY and scaleZ options.

```ruby
gl sid: "cube1", shape: "cube", cType: "solid", scr: 1.0, scg: 0.0, scb: 0.0, wire: 'N', wirer: 0.0, wireg: 1.0, wireb: 0.0, dim: 0.6
```

Unique Options:

**dim:** this is the uniform dimension of the cube in screen ratio terms.

+ Default: 0.5 
+ Valid Values are any positive number.  Although anything over 1.0 will start being bigger than the canvas (at least on the y axis).

**teapot:** draws a solid or wirefame shape of a teapot.

```ruby
  gl sid: "teapot1", shape: "teapot", cType: "solid", wire: "Y", scr: 1.0, scg: 0.0, scb: 0.0, wirer: 0.0, wireg: 1.0, wireb: 0.0, dim: 0.6
```

Unique Options:

**dim:** this is the uniform dimension of the cube in screen ratio terms.

+ Default: 0.5 
+ Valid Values are any positive number.  Although anything over 1.0 will start being bigger than the canvas (at least on the y axis).

**sphere:** draws a solid or wireframe shape of a teapot.

```ruby
gl sid: "sphere1", shape: "sphere", cType: "solid", wire: "Y", scr: 1.0, scg: 0.0, scb: 0.0, wirer: 0.0, wireg: 1.0, wireb: 0.0, dim: 0.6, radius: 0.5, slices: 16, stacks: 16
```

Unique Options:

**radius:** the radius of the sphere to be drawn in screen ratio terms.  The sphere is always round and can not be stretched in any direction when initially rendering.  ScaleX, scaleY and scaleZ can be used to reshape it after initial render.

+ Default: 0.5
+ Valid values: are any positive number.  Although anything over 1.0 will start being bigger than the canvas (at least on the y axis).

**slices:** the vertical divisions of the sphere.  The higher the number the smoother the sphere will appear, but, the more complex the shape will become in terms of processing.

+ Default: 2
+ Valid Values: any positive number.

**stacks:** the horizontal divisions of the sphere.  The higher the number the smoother the sphere will appear, but, the more complex the shape will become in terms of processing.

+ Default: 2
+ Valid Values: any positive number.

**cone:** draws a solid or wireframe shape of a cone.

```ruby
gl sid: "cone1", shape: "cone", cType: "solid", wire: "Y", scr: 1.0, scg: 0.0, scb: 0.0, wirer: 0.0, wireg: 1.0, wireb: 0.0, base: 0.5, height: 0.6, slices: 10, stacks: 10
```

Unique Options:

**base:** The base in screen ratio values of the cone to be drawn.

+ Default: 0.5
+ Valid values: are any positive number.  Although anything over 1.0 will start being bigger than the canvas (at least on the y axis).

**height:** The height in screen ratio values of the cone to be drawn.

+ Default: 0.7
+ Valid values: are any positive number.  Although anything over 1.0 will start being bigger than the canvas (at least on the y axis).

**slices:** the vertical divisions of the sphere.  The higher the number the smoother the sphere will appear, but, the more complex the shape will become in terms of processing.

+ Default: 2
+ Valid Values: any positive number.

**stacks:** the horizontal divisions of the sphere.  The higher the number the smoother the sphere will appear, but, the more complex the shape will become in terms of processing.

+ Default: 2
+ Valid Values: any positive number.

**torus:** draws a solid or wireframe "ring" shape.

```ruby
gl sid: "torus1", shape: "torus", cType: "solid", wire: "Y", scr: 1.0, scg: 0.0, scb: 0.0, wirer: 0.0, wireg: 1.0, wireb: 0.0, dInnerRadius: 0.3, dOuterRadius: 0.6, nSides: 5, nRings: 5
```

Unique Options:

**dInnerRadius:** The inner radius of the torus.  From the center of the torus until you reach the inner wall of the torus/ring.

+ Default: 0.3
+ Valid values: are any positive number.  Although anything over 1.0 will start being bigger than the canvas (at least on the y axis).

**dOuterRadius:** The outer radius of the torus.  From the center of the torus until you reach the outer wall of the torus/ring.

+ Default: 0.5
+ Valid values: are any positive number.  Although anything over 1.0 will start being bigger than the canvas (at least on the y axis).

**nsides:** is the number of sides for each radial section.

+ Default: 3
+ Valid value is any positive number.

**nrings:** is the number radial divisions for the torus.

+ Default: 5
+ Valid value is any positive number.

**dodecahedron:** draws a 12 faced sphere using pentagons.

```ruby
gl sid: "dodecahedron1", shape: "dodecahedron", cType: "solid", wire: "Y", scr: 1.0, scg: 0.0, scb: 0.0, wirer: 0.0, wireg: 1.0, wireb: 0.0
```

Unique Options:

**None**

**icosahedron:** draws a 20 faced sphere using triangles. 

```ruby
gl sid: "icosahedron1", shape: "icosahedron", cType: "solid", wire: "Y", scr: 1.0, scg: 0.0, scb: 0.0, wirer: 0.0, wireg: 1.0, wireb: 0.0
```

Unique Options:

**None**

**octahedron:** draws an 9 faced diamond shape.
```ruby
gl sid: "octahedron1", shape: "octahedron", cType: "solid", wire: "Y", scr: 1.0, scg: 0.0, scb: 0.0, wirer: 0.0, wireg: 1.0, wireb: 0.0
```

Unique Options:

**None**

**tetrahedron:** draws a pyramid shape.

```ruby
gl sid: "tetrahedron1", shape: "tetrahedron", cType: "solid", wire: "Y", scr: 1.0, scg: 0.0, scb: 0.0, wirer: 0.0, wireg: 1.0, wireb: 0.0
```

Unique Options:

**None**

### Shaders and Lighting

The above options were built using standard colors and lighting.  In release 1, the only openGL shader support is the ability to create materials using the cType: "shader" option.  In order for shaders to work, you must have a light in the scene.  So, this initial release has the ability to add lights and set basic shader material colors.

### Shader Material Colors

As a gentle introduction to Shader Material Colors you must know a little about how we actually see colors in the real world.  You can only see colors in the real world if there is a light source on.  In the dark, colors don't exist.  The color you see is made up of two basic interactions.  The first is the color that the object is reflecting back.  The second is the color of the light shining on the object.  These combine to make the color you see.  

For example, an object that is only defined to reflect a red color will look red to you if the light is shining a white light.  If the light is shining a green light this will combine with the red light to make the object appear yellow to you.

There are four components in openGL that is used to describe a given light reflected by the object.  They are:

+ **Ambient:** is the indirect light that enters a room and bounces multiple times around the room before lighting a particular object. Ambient light contribution depends on the light’s ambient color and the ambient’s material color.  Ambient color is the color of an object when it is in shadow. This color is what the object reflects when illuminated by ambient light rather than direct light. 
+ **Diffuse:** represents direct light hitting a surface. The Diffuse Light contribution is dependent on the incident angle. For example, light hitting a surface at a 90 degree angle contributes more than light hitting the same surface at a 5 degrees.  Diffuse light is dependent on the material colors, light colors, illuminance, light direction and normal vector.  This will define if an object looks dull or shiny.  Diffusive light is the essential color that the object reveals under pure white light. It is perceived as the color of the object itself rather than a reflection of the light. 

+ **Specular:** is the white highlight reflection seen on smooth, shinny objects. Specular light is dependent on the direction of the light, the surface normal and the viewer location.  This is often referred to as a highlight.
+ **Emissive:** is the self illumination of an object.  It is the glow of the object.  A light bulb has emissive light.

```ruby
gl sid: "teapot1", shape: "teapot", cType: "solid", wire: "Y", scr: 1.0, scg: 0.0, scb: 0.0, wirer: 0.0, wireg: 1.0, wireb: 0.0, dim: 0.6, difr: 1.0, difg: 4.0, difb: 1.0, difa: 1.0, spcr: 1.0, spcg: 1.0, spcb: 1.0, spca: 1.0, ambr: 0.0, ambg: 0.0, ambb: 0.0, amba: 1.0, shininess: 50, emmr: 0.2, emmg: 0.1, emmb: 0.1, emma 0.0, spotX: 0.0, spotY: 0.5, spotZ: -2.5, spotA: 1.0, spotcutoff: 15.0, spotexp: 0
```
 
### Shader Options

**difr:** the diffuse red component of the material.
**difg:** the diffuse green component of the material.
**difb:** the diffuse blue component of the material.
**difa:** the diffuse alpha component of the material.
**spcr:** the specular red component of the material.
**spcg:** the specular green component of the material.
**spcb:** the specular blue component of the material.
**spca:** the specular alpha component of the material.
**ambr:** the ambient red component of the material.
**ambg:** the ambient green component of the material.
**ambb:** the ambient blue component of the material.
**amba:** the ambient alpha component of the material.
**shininess:** how big the specular light point will be.
**emmr:** the emmissive red component of the material.
**emmg:** the emmissive green component of the material.
**emmb:** the emmissive blue component of the material.
**emma:** the emmissive alpha component of the material.
**spotX:** X position of the light source.
**spotY:** Y position of the light source.
**spotZ:** Z position of the light source.
**spotA:** X position of the light source.
**spotcutoff:** maximum spread angle of the light source.
**spotexp:** intensity of the distribution of the light.

Rather than go into more explanation at this point in Release 1, I will leave it to you to experiment with the above example to add lights and change the materials.  There is huge amounts of documentation on the internet covering this openGL lighting model. So, rather than trying to write another book about it I will leave it to you to track down how to use the various options to get the type of look and feel you want for your materials.

This lighting model will become a much bigger player with the planned Release 2 of SpiViz when I will add GLSL shaders to really be able to control more complex 3D scenes and effects.  At release 2, I plan on spending much more time in documenting it's uses with the Sonic Pi Visualizer.




