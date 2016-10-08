# SpiViz - Music Visualizer

SpiViz is a music visualizer for Sonic Pi.  It is written in Ruby because that is the language syntax used in Sonic Pi to create music.  It utilizes an opengl-binding library that binds Ruby to underlying opengl functionality that is natively implemented in the C language.  Opengl is a cross-platform application programming interface (API) for rendering 2D and 3D vector graphics.  The API is typically used to interact with a graphics processing unit (GPU), to achieve hardware accelerated rendering.

Silicon Graphics Inc, (SGI) started developing OpenGL in 1991 and released it in January 1992; applications use it extensively in the fields of computer-aided design (CAD), virtual reality, scientific visualization, information/analytics visualization and video games.  OpenGL is managed by the non-profit technology consortium named Khronos Group.

SpiViz utilized the open source, ruby-opengl project https://github.com/vaiorabbit/ruby-opengl to access underlying opengl C libraries from Ruby using Fiddle.  This opengl binding opens up the power of opengl graphics for ruby programmers.  

The idea behind SpiViz is to follow the pattern established by Sonic Pi in terms of generating music to be able to now generate visualizations.  SpiViz provides simple commands in Sonic Pi that create and manipulate 2D & 3D shapes, cameras, lights, etc to create these visualizations.  

For example, the key command in Sonic Pi for creating sound is the play command.  You control what sound (synth/sample) to play and what it sounds like by passing parameters to the play command.  When it is played is basically controlled by ruby looping and timing.  

The key command for SpiViz is the "gl" command.  The "gl" command stands for graphics language.  You pass parameters with the gl command to control what shapes are displayed, colors of the shape, position, scale and rotation of the shape, etc.  This "gl" command is often used in conjunction with the play command in Sonic Pi, so, that the shape appears to be in synch with note being played.

```ruby
live_loop :drums do
  sample :bd_fat, amp: 5
  gl sid: "quad2", clear: "N", shape: "quad", cType: "solid", scr: 1.0, scg: 0.0, scb: 0.0, sca: 1.0, p1x: -0.5, p1y: -0.5, p1z: -0.1, p2x: 0.5, p2y: -0.5, p2z: -0.1, p3x: 0.5, p3y: 0.5, p3z: -0.1, p4x: -0.5, p4y: 0.5, p4z: -0.1
  sleep 0.4
  gl sid: "quad2", action: "kill"
  sleep 0.1
end    
```

The above example plays a bass drum (bd_haus), displays a quad (rectangle) that is red, the rectangle is displayed for 0.4 beats and then it is killed (i.e. disappears) for 0.1 beats in the live loop.  This will create a flashing quad in time with the beat of the bass drum.

## Architecture

The basic architecture of SpiViz is client/server utilizing UDP for communication.  The SpiViz server is an extension of Sonic Pi in that it is a set of methods that are "required" by the init.rb code that is executed by Sonic Pi when Sonic Pi is launched.  This execution of init.rb is what makes the SpiViz commands available to be called in Sonic Pi.

You start the SpiViz visualizer in Sonic Pi using the spawnvisualizer command as follows:  

```ruby
spawnVisualizer
sleep 1
set_sched_ahead_time! 0.01 
```

In Release 1, you normally set the scheduled ahead time to a low number, so, that the visualizations appear to happen at the same time as the music.  There is a planned option in Release 2 to be able to pass whatever you set the scheduled ahead time delay back to the SpiViz program to delay the graphics by the same amount, but, at this time, the best approach is to just set the schedule ahead time to a very low value.

The spawnVisualizer command, starts the server program  (SpiViz.rb) in a seperate process.  It also starts the client program (SpiVizClient.rb) that is used to send the commands from Sonic Pi to the Visualizer.  When SpiViz starts executing it also opens a new window where the graphics will be displayed.  

When Sonic Pi executes a "gl" command, it takes the parameters in the gl command and sends it to a UDP socket where the SpiViz Server is listening.  The SpiViz server then takes these parameters from the gl commmand and executes methods in SpiViz that draw the shape using the opengl bindings.  

The key to using SpiViz to generate visualizations is to understand the various parameters associated with the gl command.  This is just like the need to fully understand Sonic Pi synth/play and sample command options to be able to generate music.

Section 8 of this Wiki is the "gl" command reference documentation.  This portion of the Wiki can be used much like you use help in Sonic Pi is used to look up synth and sample options.  You can use Section 8 to look up the "gl" commands and their options to display visualizations.         








 
  