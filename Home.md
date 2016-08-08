# The Midiot for Sonic Pi

## Overview
Welcome to the Midiot for Sonic Pi.  The Midiot is a suite of programs that can be viewed as an extension to Sonic Pi.  It adds the ability to play complete Midi files or portions of Midi files using Soundfont instruments from within Sonic Pi.  Say something about sonic pi....

### Midiot Suite of Programs
+ sf2sonicpi.rb - decompiles soundfont files & build soundfont based instruments
+ midi2sonicpi.rb - reads midi files and generates ruby code for sonic pi to play them
+ MidiBaseProgram.rb - "plug-in" that is loaded into Sonic Pi to provides the functionality 

## Architecture and Flow
![Architecture](https://github.com/mojoD/midiloops/blob/master/midiothighlevelarchitecture.jpg)

The basic flow for utilizing the Midiot is:
+ Run sf2sonicpi.rb to create soundfont (.sf2) based sampled instruments for Sonic Pi
+ Run midi2sonicpi.rb to read a midi file and generate Sonic Pi ruby code that plays it
+ Get into Sonic Pi and load the MidiBaseProgram.rb that is the "plug-in"
+ Select Run in Sonic Pi to play the midi song or a midi track (i.e. bass guitar part)

The Midiot was not designed to be just a midi player running in Sonic Pi and playing midi songs.  While it can certainly do this, the goal was to develop an extension to Sonic Pi that would be used by people doing **"live coding"** to develop music with the added power of being able to use Soundfont instruments and midi songs, an individual midi track or a portion of a midi track.    

A series of short YouTube Videos have been creates as a Tutorials to show you how to:
+ Read Soundfont files (.sf2) and build the Soundfont based instruments that are then used in Sonic Pi
+ Read a Midi file and generate ruby code that will play an entire midisong or individual single tracks per instrument
+ Play the Midi Song or a Midi Track in Sonic Pi
+ Use a Soundfont based instrument in traditional "Live Coding" (i.e. not using midi)
+ Mix traditional "Live Coding" and Midi using Midi-Loops to get the best of both worlds

The rest of the Wiki will include a user manual and detailed technical documentation describing how the various pieces of software work behind the scenes to add midi and Soundfont features to Sonic Pi.  This will include detailed documentation on how Soundfonts work, as well as, how Midi works within the Midiot.

## Table of Contents
+ Soundfont and sf2sonicpi Manual
+ Midi and midi2sonicpi Manual
+ Using Midiot in Sonic Pi Manual
